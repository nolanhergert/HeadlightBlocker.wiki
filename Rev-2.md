### Cost
  * Consider swapping out switching regulators to use CH32V003 on-board adc/op-amp/pwm. Saves $.10 in parts cost + $3 for extended part. But might not be as efficient?
    * Many folks just recommend using the chip and be done.
    * CNLohr has a nice nixie tube example.
  * Lower cost slightly ($.50?) and probably increase frame rate and headache by switching from OV2640 to OV7670. No hardware changes needed, w00t.
#### LCD
  * Can get away with a small number of large blocks/chunks/hexagons? Don't need 128X128, but probably requires custom LCD. You'd want one anyways
  * Move away from COB if possible? $1 vs $3 for COB from one manuf. according to EEVBlog: https://youtu.be/ZYvxgl-9tNM?t=196. However need to have flat flex cable with oh 16 connections (8x8) on it, so still kinda wide! And need to fit a lcd driver, which are generally huge! So, probably want COB in the end. 
    * Only need SPI interface for LCD (assuming COB). Only slow speeds are required for this application.
  * Is plastic desirable?
    * Glass feels more premium, less scratchable
    * However flexible plastic is easier to bend into a shape. However, it's still quite flimsy, can come out?
    * Probably hard to bend glass/plastic after LCD printing
