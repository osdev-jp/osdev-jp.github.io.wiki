QEMU 2.5.0
`qemu-system-x86_64 -cpu Conroe` の場合の HPET レジスタの値．

| フィールド | 値 | 意味 |
|-----------|----|------|
| COUNTER_CLK_PER_CAP | 0x989680 | メインカウンタの周波数 100 MHz |
| VENDOR_ID_CAP | 0x8086 | Intel 製 |
| LEG_RT_CAP | 1 | レガシー割り込みがサポートされている |
| COUNT_SIZE_CAP | 1 | 64 ビットモードで動作 |
| NUM_TIM_CAP | 2 | タイマーは 2 つ |
| REV_ID | 1 | リビジョンは 1 |