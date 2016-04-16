## Macでアセンブラ開発環境を整える
* gcc(gas)を使う
* objdumpで生バイナリを取り出す→IPL用

### objdump
* 最初は入っていないので適宜インストールする。Homebrew等が便利。
```
brew install binutils
```

* なおこの場合、objdumpは`gobjdump`という名前でインストールされる。

## intel記法を使いたい！
ソースの先頭に下記の記述を追加すればok
```
.intel_syntax noprefix
```

## 生のコードを手に入れよう！
### 例: 16bit
* 入力ソースファイルは`hello.s`
* 中間ファイルは`hello.o`
* 16ビットモードでアセンブル
* `hello.bin`にバイナリが出力される
 * `hello.bin`の先頭には`.code16`と書きましょう！（こうしないと16bitモードの機械語が出力されない）
```
gcc -c -Wall -o hello.o hello.s
gobjcopy --only-section=.text --output-target binary hello.o hello.bin
```