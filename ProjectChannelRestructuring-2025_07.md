# チャンネル再編 2025年07月 (Slack)

## 概要
* このページは参考の為に残されています。
* 目的
	* OS や低レイヤなどに関係ある話題とそうでない話題をチャンネル毎に区別できる様にする。
	* 乱雑になったチャンネルを整理する。
* [次月の議論内容](ProjectChannelRestructuring-2025_08)
* ~~コミュニティ内において合意形成はまだ終わっていない。~~ →Discord へ移行した。

## チャンネル整理の実施順序
1. [チャンネル名の整理](#チャンネル名の整理)
2. [空のチャンネルのアーカイブ化](#空のチャンネルのアーカイブ化)
3. 問題点の追加議論
4. [Discord への移行検討](#discord-への移行検討)

## チャンネル名の整理

### [@nkatani](https://osdev-jp.slack.com/team/U156FK678)さんの案
* ~~（新設）→`#雑談-コンピュータ関連以外`~~
* [`#random`](https://osdev-jp.slack.com/archives/C0XA87EM7)→`#雑談-コンピュータ関連`
* [`#雑談`](https://osdev-jp.slack.com/archives/CTC0F40TV)→`#雑談-フリートーク`
* [`#general`](https://osdev-jp.slack.com/archives/C0XA3GB7F)→`#連絡-自己紹介`/`#連絡-全体`
* [`#event`](https://osdev-jp.slack.com/archives/C626TTWMP)→`#連絡-イベント`
* [`#運営に相談`](https://osdev-jp.slack.com/archives/C094HQGNTU2)→`#相談-運営へ`
* [`#初心者質問相談`](https://osdev-jp.slack.com/archives/CGEGWHRGQ)→`#相談-初心者質問`
* [`#自作vmm`](https://osdev-jp.slack.com/archives/CA0N3LCTE)→（思案中）
* [`#進捗発表`](https://osdev-jp.slack.com/archives/CA13F2LAH)→（思案中）
* [`#未読位置消え防止用待避所`](https://osdev-jp.slack.com/archives/C07GFJP0SEQ)→（廃止検討中）

### [@カナやん](https://osdev-jp.slack.com/team/U020PRVQG20)さんの案
* [`#random`](https://osdev-jp.slack.com/archives/C0XA87EM7)→`#雑談_CS関連`
* [`#雑談`](https://osdev-jp.slack.com/archives/CTC0F40TV)
	* →`#雑談_CS以外`
	* →`#雑談_フリートーク`
* （新設）→`#独り言-名前ID`
	* ※`名前ID`は各参加者の名前。

### ~~私[@たかやま](https://osdev-jp.slack.com/team/UCA4XAX7G)の案１~~
* 重要チャンネル
	* [`#general`](https://osdev-jp.slack.com/archives/C0XA3GB7F)→`#重要-自己紹介`
	* [`#random`](https://osdev-jp.slack.com/archives/C0XA87EM7)→`#重要-情報共有-コンピュータ関連`
* 一般チャンネル
	* [`#雑談`](https://osdev-jp.slack.com/archives/CTC0F40TV)→`#一般-議論雑談-気軽にフリートーク`
	* （新設）→`#一般-議論雑談-コンピュータ以外`
	* [`#event`](https://osdev-jp.slack.com/archives/C626TTWMP)→`#一般-もくもく会`
	* [`#初心者質問相談`](https://osdev-jp.slack.com/archives/CGEGWHRGQ)→`#一般-質問相談`
	* [`#進捗発表`](https://osdev-jp.slack.com/archives/CA13F2LAH)→`#一般-進捗発表`
* 特別チャンネル
	* [`#運営に相談`](https://osdev-jp.slack.com/archives/C094HQGNTU2)→`#特別-コミュニティ管理と運営`
	* [`#未読位置消え防止用待避所`](https://osdev-jp.slack.com/archives/C07GFJP0SEQ)→`#特別-避難所`
* 専門チャンネル
	* [`#自作vmm`](https://osdev-jp.slack.com/archives/CA0N3LCTE)→`#専門-自作vmm`
* 個人チャンネル
* その他
	* 説明の修正
		* 読まれなければ説明を設ける意味は無いという意見もあったが、チャンネル名称の設計や新規参加者向けの案内や話題の誘導等の為に必要になると考える。
	* 作成手順の仮案
		* 特に運営による許可が必要になる事を明記。
	* プルリクエスト
		* https://github.com/osdev-jp/osdev-jp.github.io/pull/40

### 私[@たかやま](https://osdev-jp.slack.com/team/UCA4XAX7G)の案２
* 重要チャンネル（コミュニティに関するチャンネル、常設され定期GCの対象外となる）
	* [`#general`](https://osdev-jp.slack.com/archives/C0XA3GB7F)→`#重要-自己紹介`
	* [`#運営に相談`](https://osdev-jp.slack.com/archives/C094HQGNTU2)→`#重要-コミュニティ管理と運営`
* 一般チャンネル（議論・雑談・情報共有を行うチャンネル、常設され定期GCの対象外となる）
	* [`#random`](https://osdev-jp.slack.com/archives/C0XA87EM7)→`#一般-コンピュータ関連`
	* （新設）→`#一般-コンピュータ以外`
	* [`#雑談`](https://osdev-jp.slack.com/archives/CTC0F40TV)→`#一般-気軽にフリートーク`
	* [`#event`](https://osdev-jp.slack.com/archives/C626TTWMP)→`#一般-もくもく会`
	* [`#初心者質問相談`](https://osdev-jp.slack.com/archives/CGEGWHRGQ)→`#一般-質問相談`
	* [`#進捗発表`](https://osdev-jp.slack.com/archives/CA13F2LAH)→`#一般-進捗発表`
* 特別チャンネル（特殊な用途で使われるチャンネル）
	* [`#未読位置消え防止用待避所`](https://osdev-jp.slack.com/archives/C07GFJP0SEQ)→`#特別-避難所`
* 専門チャンネル（専門的な話題を取り扱うチャンネル）
	* [`#自作vmm`](https://osdev-jp.slack.com/archives/CA0N3LCTE)→`#専門-自作vmm`
* 個人チャンネル（特定の参加者によって管理されるチャンネル、一人につき一つまで）
* その他
	* <https://osdev.jp> に表示するチャンネルは重要・一般・特別のチャンネルのみにする。
	* 専門・個人チャンネルはウィキに記載する。
	* 専門チャンネルは何時でも自由に作成できるが、書き込みが無くなるとアーカイブされる。
	* 個人チャンネルの作成には運営による許可が必要（未許可で作成された場合は専門チャンネルと見做す）。
	* チャンネルの説明の具体的な修正案はまだ作成していないが、この案に決まり次第作成する予定。
		* [たかやま案１](#私たかやまの案１)の[プルリクエスト](https://github.com/osdev-jp/osdev-jp.github.io/pull/40)を参考にする。

### 比較表
|現行チャンネル名|[@nkatani](https://osdev-jp.slack.com/team/U156FK678)さんの[案](#nkataniさんの案)|[@カナやん](https://osdev-jp.slack.com/team/U020PRVQG20)さんの[案](#カナやんさんの案)|私[@たかやま](https://osdev-jp.slack.com/team/UCA4XAX7G)の[案２](#私たかやまの案２)|
|:--|:--|:--|:--|
|**[`#event`](https://osdev-jp.slack.com/archives/C626TTWMP)**|`#連絡-イベント`|（思案中）|`#一般-もくもく会`|
|**[`#general`](https://osdev-jp.slack.com/archives/C0XA3GB7F)**|`#連絡-自己紹介`/`#連絡-全体`|（思案中）|`#重要-自己紹介`|
|**[`#random`](https://osdev-jp.slack.com/archives/C0XA87EM7)**|`#雑談-コンピュータ関連`|`#雑談_CS関連`|`#一般-コンピュータ関連`|
|**[`#運営に相談`](https://osdev-jp.slack.com/archives/C094HQGNTU2)**|`#相談-運営へ`|（思案中）|`#重要-コミュニティ管理と運営`|
|**[`#雑談`](https://osdev-jp.slack.com/archives/CTC0F40TV)**|`#雑談-フリートーク`|`#雑談_CS以外`/`#雑談_フリートーク`|`#一般-気軽にフリートーク`|
|**[`#自作vmm`](https://osdev-jp.slack.com/archives/CA0N3LCTE)**|（思案中）|（思案中）|`#専門-自作vmm`|
|**[`#初心者質問相談`](https://osdev-jp.slack.com/archives/CGEGWHRGQ)**|`#相談-初心者質問`|（思案中）|`#一般-質問相談`|
|**[`#進捗発表`](https://osdev-jp.slack.com/archives/CA13F2LAH)**|（思案中）|（思案中）|`#一般-進捗発表`|
|**[`#未読位置消え防止用待避所`](https://osdev-jp.slack.com/archives/C07GFJP0SEQ)**|（廃止検討中）|（思案中）|`#特別-避難所`|
|**（新設する雑談チャンネル）**|~~`#雑談-コンピュータ関連以外`~~|`#雑談_CS以外`/`#雑談_フリートーク`|`#一般-コンピュータ以外`|
|**（個人が持つチャンネルの接頭辞）**|（思案中）|`#独り言-`|`#個人-`|

## 空のチャンネルのアーカイブ化
* 通称「**定期GC**」
* チャンネルが空になった場合は、その時点でアーカイブ化する。
* 通常の参加者もアーカイブ権限を持っており、コミュニティの協力でアーカイブ化を行うべき。
* 複数の話題が同時に話される事もあるので、チャンネルの作成には制限を掛けない。
* 書き込みの在るチャンネルの中で興味の無いものは各自で退出する。
* また、スター機能や「非アクティブのチャンネルから退出する」機能も活用できる。
* アーカイブしたチャンネルでもキャンバスは読む事ができる。フリープランであっても現在の所は半永久的に消えない。

## Discord への移行検討
* Discord へ移行するとしても一定期間は併用する。最終的には一本化される。
* Discord のテストは運営において既に始まっている。
* （疑問）その場合、メーリングリストや以前試用していた Zulip や提案されている GitHub Discussions はどうなるのか。
	* Zulip は使用しない。

## 過去の編集履歴
* ページ名の変更によって失われてしまったのでここに記す。
* [最新の履歴](https://github.com/osdev-jp/osdev-jp.github.io/wiki/ProjectChannelRestructuring-2025_07/_history)
* [URL が読み難かったので英語化](https://github.com/osdev-jp/osdev-jp.github.io/wiki/_compare/1f811cdbbe539590590360f05f1260d1ff28d077...275153159d1a28a7f5adce9f99d17234f09764ce)
* [fix title](https://github.com/osdev-jp/osdev-jp.github.io/wiki/_compare/353297d26d11f5a01119a015322fc27333bf9c69...1f811cdbbe539590590360f05f1260d1ff28d077)
* [目的明確化＆自分の案を再執筆](https://github.com/osdev-jp/osdev-jp.github.io/wiki/_compare/647ed4be8c22aa5801ac16832e14bc8e94746c03...353297d26d11f5a01119a015322fc27333bf9c69)
* [提案再整理](https://github.com/osdev-jp/osdev-jp.github.io/wiki/_compare/7058b489ed52ffe45a21e3daad249ff161a4bd5c...647ed4be8c22aa5801ac16832e14bc8e94746c03)

## 執筆者情報
* [@Takym](https://github.com/Takym)
