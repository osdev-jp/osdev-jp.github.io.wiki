## Macでアセンブラ開発環境を整える
* gcc(gas)を使う
* objdumpで生バイナリを取り出す→IPL用

### objdump
* 最初は入っていないので適宜インストールする。Homebrew等が便利。
```
brew install binutils
```

* なおこの場合、objdumpは`gobjdump`という名前でインストールされる。
