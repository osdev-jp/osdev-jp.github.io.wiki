## MBRの書き方（USBメモリ編）
* 参考資料
 * http://hrb.osask.jp/wiki/?advance%2Fhddboot

```
gobjdump -D hello.bin -b binary -m i386 -M data16,addr16
```

## QEMUで仮想ハードディスク
```
qemu-img create testhdd.img 128M
```
* Macでマウント
```
hdid -nomount testhdd.img
```
*これでフォーマットとか全部できる

