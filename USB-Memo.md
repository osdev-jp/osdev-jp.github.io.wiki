USB のホスト側の制御（特に xHCI）についてのメモ書き

2017/08/05 by uchan

## USB 制御の概要

USB を制御するには、いくつかの層のドライバを書く必要がある。

- USB クラスドライバ：例えば HID（キーボードやマウス）とか、Web カメラとか用のドライバ
- USB ドライバ：USB 規格で規定された、データのやり取りとかを実装する部分
- ホストコントローラドライバ：xHCI など、ホストコントローラを制御する部分
- PCI ドライバ：ホストコントローラは PCI バスに繋がることが前提になっているので、PCI ドライバも必要

USB 規格はあくまでもデータのやり取りの形式（フレームの構造、USB 機器とやり取りする際のプロトコルなど）を規定している。
USB 規格と物理層をつなぐのがホストコントローラで、これは USB 規格とは別物。

## 資料リンク

- USB
    - USB 規格の解説 http://wiki.osdev.org/USB
- xHCI
    - インテルの xHCI 規格書 [xHCI for Universal Serial Bus: Specification](https://www.intel.co.jp/content/www/jp/ja/io/universal-serial-bus/extensible-host-controler-interface-usb-xhci.html)
- PCI
    - [PCI メモ](./PCI-Memo)