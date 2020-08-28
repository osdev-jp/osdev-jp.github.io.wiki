# OpeLa 言語仕様

## プログラム例：割り込み

IDT の 21 に割り込みハンドラを登録し，割り込み許可（sti）する例です。

```
// パディングを絶対に入れない構造体の定義
// foo'bar は特別な構文で，接頭辞 foo が共通するメンバがグループ化される
type idtEntry packed_struct {
  Offset'Low       address16
  SegmentSelector  uint16
  IST              uint3
  _                uint5
  Type             uint4
  _                uint1
  DPL              uint2
  P                uint1
  Offset'Middle    address16
  Offset'High      address32
  _                uint32
}

// こちらは適切にパディングが入る構造体
type stackFrame struct {
  SS    uint16
  SP    address
  Flags uint64
  CS    uint16
  IP    address
}

// グローバル変数
var (
  idt idtEntry[256]
)

func notifyEndOfInterrupt() {
  // 組み込みの Atomic 型を使ってレジスタアクセス
  eoi *Atomic<uint32> := address(0xfee000b0)
  eoi->Store(0);
  // same as: *Atomic<uint32>(address(0xfee000b0))->Store(0)
}

// interrupt service routine
isr intHandler21(stackFrame *stackFrame) {
  Printk("INT21 CS:RIP = {:02x}:{:08x}\n", stackFrame->CS, stackFrame->IP)
  notifyEndOfInterrupt()
}

func main(argc int, argv *byte) {
  idt[21] = {
    .offset = &intHandler21, .segment_selector = 1 * 8,
    .type = 14, .dpl = 0, .p = 1
  }
  idtr packed_struct { _ uint16, _ address } := { sizeof(idt) - 1, &idt }
  intrin::Lidt(&idtr)
  intrin::Sti()

  for {
    intrin::Hlt()
  }
}
```