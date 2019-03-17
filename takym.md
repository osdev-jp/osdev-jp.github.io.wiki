# Takym
自作OSの知識はまだまだ浅いです。今は[OS開発用のIDE](https://github.com/Takym/OSDeveloper)を開発しています。
Takymは ~~「タキム」~~ では無く **「たかやま」** と読みます。

## 目次
- [リンク](#links)
- [OSに関係のあるプロジェクト](#projects)
- [UEFI(vUDK2018) on Windows 10](#udk18_on_win10)
- [自分用のメモ](#memo)
***

## <a id="links"></a>リンク
- [FC2 ブログ](http://takymsystems.blog.fc2.com)
- [FC2 ブログ - 目次](https://takymsystems.blog.fc2.com/blog-entry-84.html)
- [@takym0818 on Twitter](https://twitter.com/takym0818)
- [@Takym on GitHub](https://github.com/Takym)
***

## <a id="projects"></a>OSに関係のあるプロジェクト
|名前|プロジェクト ページ|説明|備考/状態|
|:--|:--|:--|:--|
|OSDeveloper|[GitHub](https://github.com/Takym/OSDeveloper)|OSの開発ができるIDEになる予定です。|開発中|
|Takym/osdev-jp.github.io|[GitHub](https://github.com/Takym/osdev-jp.github.io)|osdev.jpのウェブサイトを個人的に改造しています。リポジトリは[osdev-jp/osdev-jp.github.io](https://github.com/osdev-jp/osdev-jp.github.io)をforkして作りました。|開発継続中|
***

## <a id="udk18_on_win10"></a>UEFI(vUDK2018) on Windows 10
Windows10上ではvUDK2018を以下の様にインストールします。
※これは備忘録です。間違いがあるかもしれません。自分の環境ではこれで上手くいきました。

0. (CygwinかMinGWをインストールする必要がある？)(僕の環境ではインストールされています。)
1. NASMをインストールする。インストール先のディレクトリ名に空白を含めてはいけない。
    - 例：`C:\nasm\`
2. NASM_PREFIXとPATHにNASMのインストールディレクトリを指定する。
3. Microsoft Visual Studio 2017をインストールする。(していなければ)
    - ワークロードから「C++ によるデスクトップ開発」を選択しておく。
    - 「C++ による Linux 開発」は選択しなくても問題ありません。
4. EDK II(vUDK2018)を適当なディレクトリに配置する。そのディレクトリをWORKSPACEと呼ぶ。
5. `%WORKSPACE%\BaseTools\Bin\Win32`内に[https://github.com/tianocore/edk2-BaseTools-win32](https://github.com/tianocore/edk2-BaseTools-win32)からダウンロードしてきたツールを入れる。
6. `edksetup.bat`を実行。
7. `%WORKSPACE%\Conf\tools_def.txt`から`/WX`を全て削除。
8. `%WORKSPACE%\Conf\target.txt`の設定を確認する。
9. `build`してテストする。
***

## <a id="memo"></a>メモ
低レイヤに関する自分用のメモです。Slack等で流れた会話を自分なりに要約しています。
<!-- コメントアウト -->
