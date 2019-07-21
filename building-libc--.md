OS を C++ で開発する場合，標準ライブラリ無しでは言語のコア機能しか使えず C++ の旨味が出し切れません。
そこで C++ 標準ライブラリ libc++ を自作 OS 向けにビルドする方法を紹介します。
動作確認をした環境は Ubuntu 18.04，ビルドに用いたコンパイラは Clang 7.0.1 です。

libc++ は標準 C ライブラリに依存しています。また，アーキテクチャ依存の一部機能を提供するために libc++abi を必要とします。
本記事では標準 C ライブラリとして Newlib を採用しています。

## 変数定義

まずは以降の手順で共通に使う変数を定義します。

    BASEDIR=/usr/local/src
    PREFIX=/usr/local/x86_64-elf
    COMMON_CFLAGS="-nostdlibinc -O2 -D__ELF__ -D_LDBL_EQ_DBL -D_GNU_SOURCE -D_POSIX_TIMERS"
    CC=clang
    CXX=clang++
    TARGET_TRIPLE=x86_64-elf

`BASEDIR` はビルドに必要なファイルを置くディレクトリへのパスです。どこでもいいでしょう。
`PREFIX` はビルドした生成物を最終的に配置するディレクトリへのパスです。これもどこでも大丈夫です。

`COMMON_CFLAGS` は基本的にこの通り指定してください。うまくビルドできるように調整してあります。

`CC` と `CXX` はビルドに用いるコマンドを指定します。システムによってはバージョン付きのコマンド名 `clang-7` などを指定する必要があるかもしれません。

`TARGET_TRIPLE` はクロスコンパイル用の指定です。トリプルというだけあって `machine-vendor-operatingsystem` という形です。しかし，実は 4 番目がある場合があります。 `x86_64-elf` は machine=x86_64，vendor=unknown，operatingsystem=none で，4 番目が elf という意味になります。

## Newlib のビルド

Newlib のソースコードをダウンロードし，configure して make します。

    cd $BASEDIR
    git clone --depth 1 --branch fix-build https://github.com/uchan-nos/newlib-cygwin.git

Newlib 公式リポジトリではなく私（uchan）のリポジトリからダウンロードしてきます。公式リポジトリのものをそのまま使うとビルドがエラーになってしまうため，修正を行っています。

    cd $BASEDIR
    mkdir build_newlib
    cd build_newlib
    ../newlib-cygwin/newlib/configure \
      CC=$CC \
      CC_FOR_BUILD=$CC \
      CFLAGS="-fPIC $COMMON_CFLAGS" \
      --target=$TARGET_TRIPLE --prefix=$PREFIX --disable-multilib --disable-newlib-multithread
    make -j 4
    make install

ソースコードのツリーの外側にビルド用ディレクトリを作ります。
そうするとビルド用ディレクトリを削除しさえすれば何回でもきれいな環境でビルドし直せます。

`--disable-multilib` は 32 ビット版と 64 ビット版の両方を同時にビルドする multilib という機能を無効化します。これが有効なままだとビルドに失敗することがあります。

`--disable-newlib-multithread` はマルチスレッドサポートを無効にします。
マルチスレッドは OS のサポートが必要なので，無効化しておかないと OS にリンクした際にマルチスレッド関連の関数がいくつか要求されてしまいます。

## libc++abi のビルド

libc++abi のソースコードをダウンロードし，cmake して make します。

    cd $BASEDIR
    git clone --depth 1 --branch llvmorg-7.0.1 https://github.com/llvm/llvm-project.git

念の為，使用するコンパイラバージョン（7.0.1）に合わせたライブラリをダウンロードしています。
他のバージョンでもそのままか，少し修正することでビルド可能かと思います。

`--depth 1` とすることで Git の全履歴ではなく特定のコミットだけを取得することになり，clone が高速になります。

    cd $BASEDIR
    mkdir build_libcxxabi
    cd build_libcxxabi
    cmake -G "Unix Makefiles" \
      -DCMAKE_INSTALL_PREFIX=$PREFIX \
      -DCMAKE_CXX_COMPILER=$CXX \
      -DCMAKE_CXX_FLAGS="-I$PREFIX/include $COMMON_CFLAGS -D_LIBCPP_HAS_NO_THREADS" \
      -DCMAKE_C_COMPILER=$CC \
      -DCMAKE_C_FLAGS="-I$PREFIX/include $COMMON_CFLAGS -D_LIBCPP_HAS_NO_THREADS" \
      -DCMAKE_TRY_COMPILE_TARGET_TYPE=STATIC_LIBRARY \
      -DCMAKE_BUILD_TYPE=Release \
      -DLIBCXXABI_LIBCXX_INCLUDES="$BASEDIR/llvm-project/libcxx/include" \
      -DLIBCXXABI_ENABLE_EXCEPTIONS=False \
      -DLIBCXXABI_ENABLE_THREADS=False \
      -DLIBCXXABI_TARGET_TRIPLE=$TARGET_TRIPLE \
      -DLIBCXXABI_ENABLE_SHARED=False \
      -DLIBCXXABI_ENABLE_STATIC=True \
      $BASEDIR/llvm-project/libcxxabi
    
    make -j4
    make install

Newlib のときと同様，ソースコードのツリーの外側にビルド用ディレクトリを作ります。

    cd $BASEDIR
    mkdir build_libcxx
    
    cmake -G "Unix Makefiles" \
      -DCMAKE_INSTALL_PREFIX=$PREFIX \
      -DCMAKE_CXX_COMPILER=$CXX \
      -DCMAKE_CXX_FLAGS="-I$PREFIX/include $COMMON_CFLAGS" \
      -DCMAKE_CXX_COMPILER_TARGET=$TARGET_TRIPLE \
      -DCMAKE_C_COMPILER=$CC \
      -DCMAKE_C_FLAGS="-I$PREFIX/include $COMMON_CFLAGS" \
      -DCMAKE_C_COMPILER_TARGET=$TARGET_TRIPLE \
      -DCMAKE_TRY_COMPILE_TARGET_TYPE=STATIC_LIBRARY \
      -DCMAKE_BUILD_TYPE=Release \
      -DLIBCXX_CXX_ABI=libcxxabi \
      -DLIBCXX_CXX_ABI_INCLUDE_PATHS="$BASEDIR/llvm-project/libcxxabi/include" \
      -DLIBCXX_CXX_ABI_LIBRARY_PATH="$PREFIX/lib" \
      -DLIBCXX_ENABLE_EXCEPTIONS=False \
      -DLIBCXX_ENABLE_FILESYSTEM=False \
      -DLIBCXX_ENABLE_MONOTONIC_CLOCK=False \
      -DLIBCXX_ENABLE_RTTI=False \
      -DLIBCXX_ENABLE_THREADS=False \
      -DLIBCXX_ENABLE_SHARED=False \
      -DLIBCXX_ENABLE_STATIC=True \
      -DLIBCXX_HAS_GCC_S_LIB=0 \
      $BASEDIR/llvm-project/libcxx
    
    make -j4
    make install
