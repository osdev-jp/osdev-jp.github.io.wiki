[Takym](Takym) > QA

# 質疑応答
このページでは低レイヤに関する質問とその回答をまとめています。
下記に該当する質問が無い場合は Slack の [#初心者質問相談](https://osdev-jp.slack.com/messages/CGEGWHRGQ/) チャンネルに訪れてみてください。

## 目次
* [機械語](#machine_language)
* [メモリ](#memory)
* [BIOS/UEFI](#bios_uefi)
* [文字コード](#encoding)
* [その他](#misc)

## <a id="machine_language" href="#machine_language">機械語</a>

### **質問**: 機械語命令に数字が使われる事はありますか？
<details>
<summary><strong>回答</strong>: あります。</summary>

例えば x86 では下記の様な命令があります。

|命令       |説明 (概略)                                         |参考                                                                |
|:----------|:---------------------------------------------------|:-------------------------------------------------------------------|
|`CMPXCHG8B`|レジスタとメモリ上の値を比較し等しければ交換します。|<https://www.felixcloutier.com/x86/cmpxchg8b:cmpxchg16b>            |
|`CRC32`    |[巡回冗長検査]します。                              |<https://www.felixcloutier.com/x86/crc32>                           |
|`INT3`     |デバッグ時に使用されます。                          |<https://x86.puri.sm/html/file_module_x86_id_142.html>              |
|`UD2`      |無効命令例外を発生させます。                        |<https://mudongliang.github.io/x86/html/file_module_x86_id_318.html>|

</details>

--------

### **質問**: GCC のインラインアセンブラの `"a"(arg0)` や `"Nd"(arg1)` は何を意味しますか？
<details>
<summary><strong>回答</strong>: オペランド制約を意味します。</summary>

* `a` は **EAX** レジスタを表します。
* `d` は **EDX** レジスタを表します。
* `N` は8ビット即値の命令エンコーディングを優先する事を表します。
	* `IN` 命令と `OUT` 命令で使用されます。
* `Nd` は `N` と `d` の両方を指定しています。

#### 参考
* <https://gcc.gnu.org/onlinedocs/gcc/Constraints.html>
* <https://gcc.gnu.org/onlinedocs/gcc/Machine-Constraints.html>
* <https://wocota.hatenadiary.org/entry/20090628/1246188338>
* <https://msyksphinz.hatenablog.com/entry/2016/03/28/020000>
* <https://wiki.onakasuita.org/pukiwiki/?%E3%82%AA%E3%83%9A%E3%83%A9%E3%83%B3%E3%83%89%E5%88%B6%E7%B4%84>
* <https://github.com/torvalds/linux/blob/3dbdb38e286903ec220aaf1fb29a8d94297da246/arch/x86/include/asm/io.h#L275-L287>

#### 補足
これは GCC における仕様です。
[Microsoft Visual C] の[インラインアセンブラの仕様](https://docs.microsoft.com/ja-jp/cpp/assembler/inline/inline-assembler?view=msvc-160)とは異なります。

</details>

--------

## <a id="memory" href="#memory">メモリ</a>

### **質問**: C言語で構造体のアライメントを無効化する方法を教えてください。
<details>
<summary><strong>回答</strong>: 属性 <code>__attribute__((packed))</code> を構造体に付与します。</summary>

* 下記の様に属性を指定します。
	```c
	typedef struct _STRUCT_A_ {
		unsigned int   id;
		unsigned char *name;
	} __attribute__((packed)) StructA;
	```
* [Microsoft Visual C] では下記の様に [`#pragma pack`] を使って記述できます。
	```c
	#pragma pack(1)

	typedef struct _STRUCT_A_ {
		unsigned int   id;
		unsigned char *name;
	} StructA;

	#pragma pack()
	```

#### 補足
[データ構造アライメント]はメモリ上のデータを効率的に配置する為に利用されています。

</details>

--------

## <a id="bios_uefi" href="#bios_uefi">BIOS/UEFI</a>

### **質問**: リアルモードで BIOS (`INT 0x10` 命令) を使わずに描画処理を行う方法はありますか？
<details>
<summary><strong>回答</strong>: ありますが、難易度は高いです。</summary>

BIOS (`INT 0x10` 命令) を使わずに描画処理を行うには下記の方法が考えられます。
* グラフィックコントローラ、ビデオチップ、GPU等の仕様書を入手する。
	* 仕様書は有料である場合や公開されていない場合もあります。
* [X Window System] 等既存のオープンソースシステムを利用または解析する。

#### 補足
BIOS ROM に保存されているコードの解析は利用規約や著作権に抵触する可能性があります。

</details>

--------

## <a id="encoding" href="#encoding">文字コード</a>

### **質問**: 「あ」という文字のコードポイントは Unicode では `U+3042` ですが、「あ」と書かれたファイルには `30 42` という値は見つかりません。
<details>
<summary><strong>回答</strong>: UTF-16BE または UTF-32BE 以外の文字コードで保存されている可能性があります。</summary>

[Unicode] では必ずコードポイントと同じ値がファイルに保存される訳では無く、通常は [UTF-8]、[UTF-16]、[UTF-32] のいずれかに符号化してから保存されます。
「あ」（U+3042）という文字の場合は文字コード毎に下記の様に変換されます。

* **UTF-8**: `E3 81 82`
* **UTF-16LE**: `42 30`
* **UTF-16BE**: `30 42`
* **UTF-32LE**: `42 30 00 00`
* **UTF-32BE**: `00 00 30 42`

#### 補足
C言語の型 `wchar_t` はワイド文字型であり、どの文字コードを使うかは規定されておらず、環境依存になります。コンパイラやOSなどにより異なります。
上記で挙げた文字コードではない可能性もあります。
どの文字コードが使われるかは適宜確認する必要があります。

</details>

--------

## <a id="misc" href="#misc">その他</a>

### **質問**: 立方体を回転させるプログラムの作り方を教えてください。
<details>
<summary><strong>回答</strong>: <a href="http://k.osask.jp/wiki/?p20191125a">こちらのページ</a>を参考にしてください。</summary>

(書きかけ...)

</details>

--------

<!-- リンク (名前の昇順) -->
[`#pragma pack`]:         https://docs.microsoft.com/ja-jp/cpp/preprocessor/pack?view=msvc-160
[Microsoft Visual C]:     https://docs.microsoft.com/ja-jp/cpp/?view=msvc-160
[Unicode]:                https://ja.wikipedia.org/wiki/Unicode
[UTF-8]:                  https://ja.wikipedia.org/wiki/UTF-8
[UTF-16]:                 https://ja.wikipedia.org/wiki/UTF-16
[UTF-32]:                 https://ja.wikipedia.org/wiki/UTF-32
[X Window System]:        https://ja.wikipedia.org/wiki/X_Window_System
[巡回冗長検査]:           https://ja.wikipedia.org/wiki/%E5%B7%A1%E5%9B%9E%E5%86%97%E9%95%B7%E6%A4%9C%E6%9F%BB
[データ構造アライメント]: https://ja.wikipedia.org/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E6%A7%8B%E9%80%A0%E3%82%A2%E3%83%A9%E3%82%A4%E3%83%A1%E3%83%B3%E3%83%88

<!-- テンプレート

### **質問**: 質問文
<details>
<summary><strong>回答</strong>: 回答文</summary>

詳細

</details>

--------

-->
