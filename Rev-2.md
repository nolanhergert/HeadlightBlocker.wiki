### Cost
  * Consider swapping out switching regulators to use CH32V003 on-board adc/op-amp/pwm. Saves $.10 in parts cost + $3 for extended part. But might not be as efficient?
    * Many folks just recommend using the chip and be done.
    * CNLohr has a nice nixie tube example.
  * Lower cost slightly ($.50?) and probably increase frame rate and headache by switching from OV2640 to OV7670. No hardware changes needed, w00t.
  * CH32X033 or CH641?
#### LCD
  * Instead of having 2-3 CH32V003 running custom driving firmware, can maybe do a custom COB instead? Will reduce connector size and size of center module. But likely increase cost. Emailed the international Sitronix sales rep to see what options were. 
  * Is plastic desirable?
    * Glass feels more premium, less scratchable
    * However flexible plastic is easier to bend into a shape. However, it's still quite flimsy, can come out?
    * Probably hard to bend glass/plastic after LCD printing
