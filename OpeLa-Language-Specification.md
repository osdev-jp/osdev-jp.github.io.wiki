# OpeLa 言語仕様

プログラム例

```
type IDTEntry struct [[packed]] {
  offset@low       uint16
  segment_selector uint16
  ist              uint3
  _                uint5
  type             uint4
  _                uint1
  dpl              uint2
  p                uint1
  offset@middle    uint16
  offset@high      uint32
  _                uint32
}

var (
  idt IDTEntry[256]
)

func intHandler21() void {
  
}

func main(argc int, argv char*) int {
  idtr struct [[packed]] { _ uint16, _ void* } := { sizeof(idt) - 1, &idt }
  intrin::lidt(&idtr)
  intrin::sti()
}
```