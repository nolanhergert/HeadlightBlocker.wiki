### Cost
  * Consider swapping out switching regulators to use CH32V003 on-board adc/op-amp/pwm. Saves $.10 in parts cost + $3 for extended part. But might not be as efficient?
    * Many folks just recommend using the chip and be done.
    * CNLohr has a nice nixie tube example.
  * Lower cost slightly ($.50?) and probably increase frame rate and headache by switching from OV2640 to OV7670. No hardware changes needed, w00t.