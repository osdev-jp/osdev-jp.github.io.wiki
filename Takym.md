<!-- # Takym -->
最新の自己紹介は <https://takym.github.io> に書いています。
下記の情報はかなり古いため注意してください。

---

今現在はOS開発の為の準備を進めています。
Takym は「たかやま」と読みます。

最近は .NET ランタイムを他のOS無しで動かす方法に興味があります。

## 目次
- [リンク](#links)
- [OSに関係のあるプロジェクト](#projects)
- [日本の低レイヤコミュニティ・OS開発プロジェクト](#communities)
- [いずれ日本語に翻訳したい資料](#specs)
- [質疑応答](#QA)
- [自分用のメモ](#memo)
    - [EDK II (edk2-stable202208) on Windows 10](#edk2-stable202208_on_win10)
    - [EDK II (vUDK2018) on Windows 10](#udk18_on_win10)
    - [巨大なコードの読み方](#memo_0000)
    - [GDTのGビット](#memo_0001)
    - [VGAのカラーパレット](#memo_0002)
    - [Rust](#memo_0003)
    - [HLT命令と特権](#memo_0004)
    - [UEFIの注意点](#memo_0005)
    - [プロテクトモード移行とパイプライン](#memo_0006)
    - [スタック領域の場所とページング](#memo_0007)
    - [UEFIアプリケーションの開発について](#memo_0008)
    - [Legacy BIOS に関する資料](#memo_0009)
<!-- #memo_xxxx は 16進数で記述する -->

***

## <a id="links"></a>リンク
- [FC2 ブログ](http://takymsystems.blog.fc2.com)
- [@takym_ on Twitter](https://twitter.com/takym_)
- [@Takym on GitHub](https://github.com/Takym)

***

## <a id="projects"></a>OSに関係のあるプロジェクト

|名前|リポジトリ|説明|備考/状態|
|:--|:--|:--|:--|
|Exyzer|<https://github.com/YigtyORG/Exyzer>|CPU の動きを理解する為のウェブアプリです。|開発継続中|
|OSDeveloper|<https://github.com/Takym/OSDeveloper>|OSの開発ができるIDEになる予定でした。OSを自作したら別の形を模索して再開するかもしれません。|開発中断|

***

## <a id="communities"></a>日本の低レイヤコミュニティ・OS開発プロジェクト
少しまとめてみましたが、完全では無いです。
* [osdev-jp](http://osdev.jp/)
* [OSASK計画](http://osask.net/)
	* [30日でできる！ OS自作入門 公式Wiki](http://hrb.osask.jp/wiki/)
	* [KのKiwi](http://k.osask.jp/wiki/)
	* [Essen](http://essen.osask.jp/)
	* [OSECPU-VM](http://osecpu.osask.jp/wiki/)
	* [KH-FDPL](http://khfdpl.osask.jp/wiki/)
	* [OS Wiki](http://oswiki.osask.jp/)
		* [web archive](https://web.archive.org/web/20160530095714/http://community.osdev.info/index.php?cmd=list)
	* [高密度プログラム研究所](http://hdp.osask.jp/)
* [Mona OS](http://monaos.org/)
	* [Mona OS Wiki](http://wiki.monaos.org/)
	* Monacoin とは関係無い。両方とも2ch発祥。
* [Kozos](http://kozos.jp/kozos/)
* [はりぼて友の会](https://ja.osdn.net/projects/haribote/)
	* [web archive](http://web.archive.org/web/20170616232240/http://haribote.org/)
* その他日本産Linux等：[Wikipedia 日本のLinux開発](https://ja.wikipedia.org/wiki/日本のLinux開発)
	* [web archive](https://web.archive.org/web/20201121051246/https://ja.wikipedia.org/wiki/%E6%97%A5%E6%9C%AC%E3%81%AELinux%E9%96%8B%E7%99%BA)

***

## <a id="specs"></a>いずれ日本語に翻訳したい資料
- [UEFI](https://uefi.org/specifications)
    - [UEFI 2.9](Takym-UEFI_2.9)
- [Intel SDM](https://software.intel.com/content/www/jp/ja/develop/articles/intel-sdm.html)

***

## <a id="QA"></a>質疑応答
* [最新](https://osdev.jp/wiki/Takym-QA) ([Wiki](https://github.com/osdev-jp/osdev-jp.github.io/wiki/Takym-QA))
* [最古](https://github.com/osdev-jp/osdev-jp.github.io/wiki/Takym-QA/a230a5df406bc2644ac582dff8eb2945994fa245)

***

## <a id="memo"></a>自分用のメモ
低レイヤ技術に関する自分用のメモです。
間違い等がありましたら、ご指摘お願いいたします。
このメモでは、CPU は基本的に x86_32 または x86_64 を想定しています。

### <a id="edk2-stable202208_on_win10"></a>EDK II (edk2-stable202208) on Windows 10
0. 下記を予めインストールする。
	* [NASM](https://nasm.us/)
		* 環境変数 `NASM_PREFIX` にインストール先ディレクトリを記入する。
	* [Cygwin](https://www.cygwin.com/)
		* `C:\cygwin` にインストールする。
	* [Python](https://www.python.org/)
		* 環境変数 `PYTHON_HOME` にインストール先ディレクトリを記入する。
	* [Microsoft Visual Studio 2019](https://visualstudio.microsoft.com/ja/vs/older-downloads/)
		* 標準の場所にインストールする。
		* ワークロード「C++ によるデスクトップ開発」
		* 現時点では Microsoft Visual Studio 2022 に対応していない。
1. 任意のリポジトリを開いて下記のコマンドを実行する。
	```bat
	git submodule add https://github.com/tianocore/edk2.git modules/edk2
	cd modules/edk2
	git checkout edk2-stable202208
	git submodule update --init --recursive
	edksetup.bat Rebuild
	edksetup.bat
	```
2. `modules/edk2/Conf/tools_def.txt` から `/WX` を全て削除する。
3. `modules/edk2/Conf/target.txt` の `TOOL_CHAIN_TAG` を `VS2019` に設定する。
4. リポジトリのルートディレクトリで下記のコマンドを実行して、ビルドできるか確認する。
	```bat
	modules\edk2\edksetup.bat
	build
	```
	* `- Done -` と表示され、`modules/edk2/Build/EmulatorIA32/DEBUG_VS2019` が生成されれば成功。
<!-- 5. **EDK II LIBC** をインストールする方法
	1. リポジトリのルートディレクトリで下記のコマンドを実行する。
		```bat
		git submodule add https://github.com/tianocore/edk2-libc.git modules/edk2-libc
		git submodule update --init --recursive
		``` -->
* 参考：<https://github.com/tianocore/tianocore.github.io/wiki/Windows-systems#compile-tools>

### <a id="udk18_on_win10"></a>EDK II (vUDK2018) on Windows 10
Windows 10 (1709 ビルド 16299.1087) での EDK II (vUDK2018) の自分の環境では上手くできたインストール方法です。

0. [vUDK2018](https://github.com/tianocore/edk2/releases/tag/vUDK2018) からツールキットをダウンロードする。
1. NASM をインストールする。(インストール先のパスは空白を含めると上手く読み込めなくなる)
    - 例: `C:\nasm\`
2. 環境変数の NASM_PREFIX と PATH に NASM のインストール先のディレクトリを追加する。
3. Microsoft Visual Studio 2017 の「C++ によるデスクトップ開発」をインストールする。
4. Cygwin か MinGW をインストールする？ (必要かどうかは試していません。)
5. ダウンロードしておいたツールキットを適当なディレクトリに配置する。
    - ここでは便宜的に `%WORKSPACE%` 呼ぶ。
6. `%WORKSPACE%\BaseTools\Bin\Win32` 内に [edk2-BaseTools-win32](https://github.com/tianocore/edk2-BaseTools-win32) からダウンロードしてきたツールを入れる。
6. `edksetup.bat` を実行。
7. `%WORKSPACE%\Conf\tools_def.txt` から `/WX` を全て削除。
8. `%WORKSPACE%\Conf\target.txt` の `TOOL_CHAIN_TAG` を `VS2017` に変更する。
9. `build` してテストする。

***

<!--
### <a id="udk18_on_win10"></a>UEFI(vUDK2018) on Windows 10
Windows10上ではEDK2vUDK2018を以下の様にインストールします。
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
-->

### <a id="memo_0000"></a>巨大なコードの読み方
- [GNU GLOBAL](https://www.tamacom.com/global-j.html)：GNU製のコードリーディングを手伝ってくれるツール。タグ付けしてくれるのが特徴。
- [カーネルソースツアー](https://www.tamacom.com/tour-j.html)
- [Vimでコードリーディング](https://garasubo.github.io/hexo/2014/04/19/code-reading.html)

***

### <a id="memo_0001"></a>GDTのGビット
- GDT の G-bit フラグが立っている場合、4KB(=0x1000bytes)単位で設定できる様になる。
- リミットに特定の値 `a` を設定した場合は、範囲は `a + 0x0FFF` までとなる。
- 例えばリミットに `0x54321` を設定したい場合は `0x54` を書き込むだけで良い。
    - ただし、範囲は `0x54FFF` までとなり、使わない 3294 バイト分の領域まで確保されてしまう。
- Haribote OS では以下の様に設定されている。
```c
(中略)
if (limit > 0xFFFFF) {
    ar    |= 0x8000; // G-bit = 1
    limit /= 0x1000;
}
(中略)
```

***

### <a id="memo_0002"></a>VGAのカラーパレット
- 取得する場合は`0x03C7`にパレット番号を指定して、`0x03C9`で読み込む。(RGBの順番で1バイトずつ)
- 設定する場合は`0x03C8`でパレット番号を指定して、`0x03C9`で書き込む。(RGBの順番で1バイトずつ)
- パレット番号は0～255の8ビットまで、RGBの一つの要素は0～63の6ビットまで。
- 予めカラーパレットに以下の様に設定すれば、8ビットでIIRRGGBBの様に指定できる。(Iで明暗度(Intensity)を指定できる)
```c
(中略)
int i, j;
io_out8(0x03C8, 0);
for (i = 0; i < 256; ++i) {
    j = (((i >> 6) & 3) + 1) * 4; // IIのビットを取得、0b00の時は4、0b01の時は8、0b10の時は12、0b11の時は16
    io_out8(0x03C9, (((i >> 4) & 3) + 1) * j - 1); // RRのビットを取得して書き込み、1～4の値にjを掛けて1を引く
    io_out8(0x03C9, (((i >> 2) & 3) + 1) * j - 1); // GGのビットを取得して書き込み、1～4の値にjを掛けて1を引く
    io_out8(0x03C9, (((i >> 0) & 3) + 1) * j - 1); // BBのビットを取得して書き込み、1～4の値にjを掛けて1を引く
}
(中略)
```
- カラーパレットの書き込み中は割り込みを禁止した方が良い。
- io_out8関数は8ビットのOUT命令呼び出しを表す。

***

### <a id="memo_0003"></a>Rust
- ※僕はまだRustを弄った事が無いので間違った情報を含んでいる可能性が充分あります。
- [参考スライド](https://keens.github.io/slide/Rusttohananika_donnagengoka_/)
- [利点と欠点](https://tech-blog.optim.co.jp/entry/2019/01/07/173000)
- 低レイヤ界で結構人気があるコンパイル型プログラミング言語。
- 命令型言語と関数型言語を混ぜた感じ。
- メモリ解放等がコンパイル時に静的に行われる(確認される)ので、効率が良く安全。
- 静的解析を行うので、コンパイルが通るまでが大変。ただし、不具合は出にくくなる。
- 以下は hello world プログラムの例。
```rust
fn main() {
    println!("Hello, World!!");
}
```

***

### <a id="memo_0004"></a>HLT命令と特権
- HLT命令はリング3で動きそうな処理の命令だが、動かない。
- この命令はリング0では確実に動く。(リング1、リング2で動くかどうかは知らない)
- リング3で動かせないのは、アプリケーション上で実行させるとが下記の理由でOSや他のアプリケーションが困るから。
- CPUが停止した何もしないスレッドは時間リソースの無駄になってしまう。
- CPUを停止させる位なら、他のアプリやOSに処理を渡した方が効率的になる。
- 時間の同期を行うSleep関数は実際にはスレッドは呼ばれていない。
- しかし、それでもHLT命令のリング3で動かせない制限は腑に落ちない。
- この他のセキュリティ上の理由があるのだろうか？

***

### <a id="memo_0005"></a>UEFIの注意点
- ブート処理を行ったら必ず`ExitBootServices`を呼び出してUEFIを停止させなければならない。
    - UEFIが裏で何をしているか分からない為(ハードウェアに依り実装が異なる)、OSの実行の妨げになる可能性がある。
- ブートローダーとカーネルは分ける必要は無く、UEFIアプリとしてOSを開発しても良い。
- ただし、この場合でもUEFIは停止しなければならない。

***

### <a id="memo_0006"></a>プロテクトモード移行とパイプライン
- `CR0`レジスタの値を書き換える等をしたら、CPUの動作モードを変更する事ができる。
- `CR0`の値と`0x00000001`の論理和を取り代入すると、プロテクトモードに移行する事ができる。
    - `CR0`の一番右側のビットが`1`ならプロテクトモード、`0`ならリアルモード。
- CPUにはパイプラインと呼ばれる機能があり、命令の実行中に次の命令を先に読み込んでおき、高速に実行できる様にしている。
- 動作モードを変更した後はこのパイプラインを初期化しなければならない。
- `far JMP`という命令を呼び出せば、パイプラインをフラッシュ(初期化)させる事ができ、安全に動作モードを移行させられる。
- Haribote OSでは以下の様にして動作モードを移行させている。
```asm
(中略)
		LGDT		[GDTR0]			; 暫定GDTを設定
		MOV		EAX, CR0
		AND		EAX, 0x7FFFFFFF	; bit31を0にする（ページング禁止のため）
		OR		EAX, 0x00000001	; bit0を1にする（プロテクトモード移行のため）
		MOV		CR0, EAX
		JMP		pipelineflush
pipelineflush:
		MOV		AX, 1 * 8			;  読み書き可能セグメント32bit
		MOV		DS, AX
		MOV		ES, AX
		MOV		FS, AX
		MOV		GS, AX
		MOV		SS, AX
(中略)
GDT0:
		RESB		8				; ヌルセレクタ
		DW		0xFFFF, 0x0000, 0x9200, 0x00CF	; 読み書き可能セグメント32bit
		DW		0xFFFF, 0x0000, 0x9A28, 0x0047	; 実行可能セグメント32bit（bootpack用）

		DW		0
GDTR0:
		DW		8 * 3 - 1
		DD		GDT0
(中略)
```
- 注：Haribote OSのパイプラインのフラッシュ(初期化)には`far JMP`は使われていない。
- **実機では無くQEMU** ではパイプラインのフラッシュ処理を挟まなくても正常に実行できた。
    - この後に `far JMP` を利用してカーネル本体を呼び出しているからだろうか？
    - 無駄な遅延処理を挟んでみる実験をしたけど、これでも動作した。
    - もしかしたら、正常に動作している様に見えて、実は不具合が発生しているかもしれない。
- Intelのマニュアル(SDMのVol.3の9.1.1)にはモードの移行後は `far JMP` を呼ぶ事が推奨されている。
- 内部動作については特に記載されていなかった。

***

### <a id="memo_0007"></a>スタック領域の場所とページング
* スタック領域のアドレスは`0`に初期化する。
	* スタックは領域を上の方へ伸ばす為。
	* 値が積まれるとポインタはアドレス空間の末端付近を指し示す様になる。
	* スタックポインタの初期値が決まっている為、データ容量の計算は容易。
	* ただし、この方法だとOSとアプリを同じページに格納する事ができない。
		* ページの切り替えは大きなコストが掛かる。
		* 脆弱性対策にはなる。
		* OS専用のコアとアプリ専用のコアを用意して、それぞれを非同期処理の様に通信する事で、コストを無くす事もできる。
			* この場合でも、アプリとライブラリは同じページに存在する事になる。
			* 更に、アプリとライブラリはスタックを共有する。
			* ライブラリに依ってはセキュリティ上問題になるかもしれないが、責任はOS開発者ではなく、アプリ・ライブラリ開発者になる。
			* セキュリティ確認機構を作れば問題ない。

***

### <a id="memo_0008"></a>UEFIアプリケーションの開発について
UEFIアプリケーションの開発をする時には必ずしも EDK を使う必要は無い。
最初は絶対に必要な物だと勘違いしていたが、
例えば [EDK II](https://github.com/tianocore/edk2) に付属している `Uefi.h` は
[UEFIの仕様](https://uefi.org/specifications)に合わせてインターフェースを公開しているだけであって、仕様書を見ながら自ら定義する事もできる。
EDK II に入っているソースコードは UEFI の実装の一つである。

***

### <a id="memo_0009"></a>Legacy BIOS に関する資料
Legacy BIOS に関する興味深い資料を見つけた。
<https://www.glamenv-septzen.net/view/614>

***
