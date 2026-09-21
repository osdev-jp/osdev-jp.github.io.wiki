## Core Wiki の目次
- [Core Wiki トップページ](http://osdev-jp.readthedocs.io/ja/latest/)
- [資料集](http://osdev-jp.readthedocs.io/ja/latest/general/references.html)

## GitHub Wikiの目次

新しくページを作ったら目次に付け足してください。

- [ガイドライン](./Guidlines)
- [OS 開発を始める人たちへ](./for-beginners)
- [イベントカレンダー](./event-calendar)
- [自作 OS ニュース](./homemade-os-news)
- [自作 OS リスト](./jisaku-os-list)
- [チャンネル再編](./ProjectChannelRestructuring)

### イベント
#### 自作 OS もくもく会
OS自作をやっている人々で集まって，進捗を共有したり，みんなで黙々と作業する時間を取る会です．

- [自作 OS もくもく会 イベント告知ページ](https://osdev-jp.connpass.com/)
- [自作 OS もくもく会 資料](./osdev-moku2-presentations)

#### もくもく作業会(仮称)
雑談したりしながら，勉強や作業をする会です．

- [もくもく作業会(仮称) レポート](./moku2work_index)

### 技術メモ

#### 開発環境
- [libc++ のビルド](./building-libcxx)
- [RISC-V 向け OS のリンカスクリプトの解説](https://github.com/pavehawk2007/osblog/commit/0b2cbfcb35bb6c1019b881545277dc2f4101c21c)（外部リンク）
- [Mac OSX におけるはりぼてOSの開発環境](https://hikalium.com/pages/note/20161202.html)（外部リンク）macOS や Linux ではりぼて OS をビルドするための準公式ツールセットです。
- [GDB によるデバッグ技術](./gdb-debug-techniques)
- [インラインアセンブラ](./inline-assembler)

#### ブート
- BIOS
- [UEFI](./UEFI)
    - [ブロックデバイスを読む](./UEFI-read-block-device)

#### CPU アーキテクチャ
- [x64_エンコーディングの概略.txt](https://gist.github.com/tenpoku1000/24c249e32c512611c079ce87a59a6a52) by tenpoku1000

#### メモリ管理
- セグメンテーション
- ページング

#### 割り込み
- IDT

#### システムコール
- [Syscall/Sysret](./Syscall-Instruction)

#### デバイスドライバ
- [PCI メモ](./PCI-Memo)
    - [PCI の MSI 割り込み](./PCI-MSI)
- [AHCI メモ](./AHCI-Memo)
- [USB メモ](./USB-Memo)
- [High Definition Audio メモ](./HDA-Memo)
- [シリアルポート](./serial)

#### ファイルシステム
- ext4
- FAT

#### API
- [APIとABIとシステムコールの関係](https://satoru-takeuchi.hatenablog.com/entry/2020/03/26/011858)（外部リンク）

### みんなの個人ページ
自己紹介ページやメモなどの追加はお気軽にどうぞ！

- hikaliumのメモ
    - [自己紹介](./hikalium)
    - [16bitリアルモードから32bit保護モードへの移行](./hikalium_001)
    - [ddコマンドの使い方](./hikalium_002)
    - [Macでアセンブラ開発環境を整える](./hikalium_003)
    - [雑多なコマンドメモ](./hikalium_004)

- uchan のメモ
    - [自己紹介](./uchan_nos)
    - [はりぼて OS で ELF](./uchan_haribote_elf)
    - [HPET メモ](./uchan_HPET)
    - [xHCI デバッグ奮闘記](./uchan_debugging_xhci)
    - [C++17 によるプログラミング入門](./uchan_cpp17prog_intro)
    - [OS 自作向け C++ tips](./uchan_cpp_tips)
    - [OSC 出展者向けメモ](./uchan_exhibition)
    - [OpeLa: OS も言語処理系も自作したい](./uchan-OpeLa)

- sksatのメモ
    - [自己紹介](./sksat)
    - [wikiのテスト](./sksat_test)

- zuvizudarのメモ
    - [自己紹介](./zuvizudar)

- Vanellopeのメモ
    - [自己紹介](./Vanellope)

- tenpoku1000のメモ
    - [自己紹介](./tenpoku1000)

- Takymのメモ
    - [自己紹介](./Takym)
    - [UEFI v2.9](./Takym-UEFI_2.9)
    - [質疑応答](./Takym-QA)
        - [アラインメント無効化](./Takym-QA-NoAlign)
    - [GitHub Wiki を GitHub Pages に変換する仕組み](./Takym-WikiToPages)

- kagura1050のメモ
    - [自己紹介](./kagura1050)
    - [便利なライブラリ集](./kagura1050_useful_libs)

- Tas0devのメモ
    - [自己紹介](https://github.com/osdev-jp/osdev-jp.github.io/wiki/tas0dev)

- だいみょーじんのメモ
    - [自己紹介](https://github.com/osdev-jp/osdev-jp.github.io/wiki/%E3%81%A0%E3%81%84%E3%81%BF%E3%82%87%E3%83%BC%E3%81%98%E3%82%93)

## この Wiki のルール（重要！）

- みんなが楽しく過ごせるように、マナーを守ってね。
- マナーを守れば、どのページも自由に編集して OK です。
- **利用が初めての人** は、まず自己紹介のページを作って、そこで練習してくださいね。
    - 画面右上の「New Page」ボタンから作れます。

## 勉強用リソース

OS のお勉強に使えるリソース（osdev-jp メンバーではない人が作った資料へのリンク）
- [Evolution of the x86 context switch in Linux](https://www.maizure.org/projects/evolution_x86_context_switch_linux/): x86 版 Linux におけるコンテキストスイッチの実装の変遷．