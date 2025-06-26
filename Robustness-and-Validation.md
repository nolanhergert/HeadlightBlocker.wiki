![image](https://github.com/user-attachments/assets/2ef0679b-250d-4023-802f-fdae3795de3d)

Point light sources from camera should roughly line up with what is perceived on LEDs, and vice versa. If they are consistently inconsistent (EMI or camera broken or something), then show an error on LCD somehow.


The timing of sending information to the lcd controller is *very* important in one particular situation...when in "sunglasses" mode. Which seems fairly likely actually. It might be worth delaying camera until after LCD update, interesting...

## Production firmware
* I2C to camera works to read register with known value, else panic. DONE!
* LCD loopback? Keep shifter going. Costs some pins, but maybe can double up on camera pins if high z
* Camera returns known complicated test image to confirm data interface and lilos/interrupt robustness and jitter while LCD interrupts are running full tilt. PN9 is a pseudorandom one that looks good, although it is complicated.
* Secondary light sensor using phototransistor. There were some reasons from Google AI somewhere here....



## Algorithm 
Gracefully downgrade if LCD is too dark? Else panic.


## Certifications?
While I might not technically be subject to ISO 26262, it'd be good to read and abide by.

As far as getting people to trust the product, maybe Underwriters Labs? I think the biggest vote of confidence is a recommendation from a friend though.

## Manufacturing tests
Point is not really to "PASS" an item, but rather to quickly expose and root cause manufacturing issues so you can increase your yields. Great video: https://youtu.be/bXa4KaSH4tk?si=gAbagMobs7vGB2QM

## Expensive tests
* Thermal cycling 
* IP water resistance, to some extent

