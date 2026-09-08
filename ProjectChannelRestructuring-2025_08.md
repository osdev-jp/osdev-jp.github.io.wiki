# チャンネル再編 2025年08月

## 概要
* このページは参考の為に残されています。
* 目的
	* OS や低レイヤなどに関係ある話題とそうでない話題をチャンネル毎に区別できる様にする。
	* 乱雑になったチャンネルを整理する。
* [先月の議論内容](ProjectChannelRestructuring-2025_07)
* ~~コミュニティ内において合意形成はまだ終わっていない。~~ →Discord へ移行した。
* [意見公募フォーム](https://forms.gle/wRXWKgwdqHLbXRCm8)
	* [集計](https://docs.google.com/forms/d/e/1FAIpQLSdacuiSm_jw6tSA5D3JUqHnLHFodlyCoPKyW52_I4O1iAb3bg/viewanalytics)

## チャンネル整理の実施順序
1. [チャンネル名の整理](#チャンネル名の整理)
2. [空のチャンネルのアーカイブ化](#空のチャンネルのアーカイブ化)
3. 問題点の追加議論
4. [Discord への移行検討](#discord-への移行検討)

## チャンネル名の整理
（現在、提案内容を準備中です。参考までに[先月の提案](ProjectChannelRestructuring-2025_07#チャンネル名の整理)をご確認ください。）

### Slack の現行チャンネル
* **[`#event`](https://osdev-jp.slack.com/archives/C626TTWMP)**
* **[`#general`](https://osdev-jp.slack.com/archives/C0XA3GB7F)**
* **[`#random`](https://osdev-jp.slack.com/archives/C0XA87EM7)**
* **[`#運営に相談`](https://osdev-jp.slack.com/archives/C094HQGNTU2)**
* **[`#雑談`](https://osdev-jp.slack.com/archives/CTC0F40TV)**
* **[`#自作vmm`](https://osdev-jp.slack.com/archives/CA0N3LCTE)**
* **[`#初心者質問相談`](https://osdev-jp.slack.com/archives/CGEGWHRGQ)**
* **[`#進捗発表`](https://osdev-jp.slack.com/archives/CA13F2LAH)**
* **[`#未読位置消え防止用待避所`](https://osdev-jp.slack.com/archives/C07GFJP0SEQ)**

### Discord の現行チャンネル
* インフォメーション
    * **[`#自己紹介`](https://discord.com/channels/1393134038142812195/1393134038663037090)**
    * **[`#規則＆運営からのお知らせ`](https://discord.com/channels/1393134038142812195/1393134038663037091)**
* 全体チャンネル
    * **[`#コンピュータ`](https://discord.com/channels/1393134038142812195/1393134038663037094)**
    * **[`#技術一般`](https://discord.com/channels/1393134038142812195/1393134038663037095)**
    * **[`#雑談なんでも`](https://discord.com/channels/1393134038142812195/1393134038663037096)**
    * **[`#初心者質問相談`](https://discord.com/channels/1393134038142812195/1393144772675244142)**
    * **[`#進捗発表`](https://discord.com/channels/1393134038142812195/1393145222128603206)**
    * **[`#eventわいわい`](https://discord.com/channels/1393134038142812195/1401755055131983893)**
* ボイスチャンネル
    * **[`#ラウンジ`](https://discord.com/channels/1393134038142812195/1393134038663037098)**
* 運営系
    * **[`#運営に相談`](https://discord.com/channels/1393134038142812195/1393150449519034452)**
* 個人チャンネル（略）

### 比較表
|Slack 現行|Discord 現行|
|:--|:--|
|[`#event`](https://osdev-jp.slack.com/archives/C626TTWMP)|[`#eventわいわい`](https://discord.com/channels/1393134038142812195/1401755055131983893)|
|[`#general`](https://osdev-jp.slack.com/archives/C0XA3GB7F)|[`#自己紹介`](https://discord.com/channels/1393134038142812195/1393134038663037090)|
|[`#random`](https://osdev-jp.slack.com/archives/C0XA87EM7)|[`#コンピュータ`](https://discord.com/channels/1393134038142812195/1393134038663037094)|
|[`#運営に相談`](https://osdev-jp.slack.com/archives/C094HQGNTU2)|[`#運営に相談`](https://discord.com/channels/1393134038142812195/1393150449519034452)|
|[`#雑談`](https://osdev-jp.slack.com/archives/CTC0F40TV)|[`#雑談なんでも`](https://discord.com/channels/1393134038142812195/1393134038663037096)|
|[`#自作vmm`](https://osdev-jp.slack.com/archives/CA0N3LCTE)|(N/A)|
|[`#初心者質問相談`](https://osdev-jp.slack.com/archives/CGEGWHRGQ)|[`#初心者質問相談`](https://discord.com/channels/1393134038142812195/1393144772675244142)|
|[`#進捗発表`](https://osdev-jp.slack.com/archives/CA13F2LAH)|[`#進捗発表`](https://discord.com/channels/1393134038142812195/1393145222128603206)|
|[`#未読位置消え防止用待避所`](https://osdev-jp.slack.com/archives/C07GFJP0SEQ)|(N/A)|
|(N/A)|[`#規則＆運営からのお知らせ`](https://discord.com/channels/1393134038142812195/1393134038663037091)|
|(N/A)|[`#技術一般`](https://discord.com/channels/1393134038142812195/1393134038663037095)|
|(N/A)|[`#ラウンジ`](https://discord.com/channels/1393134038142812195/1393134038663037098)|
|(個人)|(個人)|
* Slack 上の標準的な順序で並べています。

## 空のチャンネルのアーカイブ化
* （現在、[先月の提案](ProjectChannelRestructuring-2025_07#空のチャンネルのアーカイブ化)と同文です。）
* 通称「**定期GC**」
* チャンネルが空になった場合は、その時点でアーカイブ化する。
* 通常の参加者もアーカイブ権限を持っており、コミュニティの協力でアーカイブ化を行うべき。
* 複数の話題が同時に話される事もあるので、チャンネルの作成には制限を掛けない。
* 書き込みの在るチャンネルの中で興味の無いものは各自で退出する。
* また、スター機能や「非アクティブのチャンネルから退出する」機能も活用できる。
* アーカイブしたチャンネルでもキャンバスは読む事ができる。フリープランであっても現在の所は半永久的に消えない。

## Discord への移行検討
* Discord へ移行するとしても一定期間は併用する。最終的には一本化される。
* Discord の運用は既に始まっている。

## 執筆者情報
* [@Takym](https://github.com/Takym)
