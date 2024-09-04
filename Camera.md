## CMOS
Maybe OV2640 is still good pricing wise for bare CMOS.

Maybe this one if pricing is good? https://www.pixart.com/products-detail/61/PAS6329LT

I have no clue on pricing. Others that might be low cost:

| Camera  | GC0308 | OV7675 | Endoscope cam (OV6920) |
|------------|-------------|----|----|
| Cost  | ?? | ?? | ?? |
| Size  | 3x2 mm  | 3x3 mm | 1x1mm |
| Standby current | 10 uA | 20 uA | ?? |
| Wakeup time | ?? | ?? | ?? |
| Interface | | | | NTSC, annoying potentially? |

  * https://www.uctronics.com/1/9-ov7675-standalone-vga-coms-camera-module.html (7.5mm connector, half size I think!)
    * ArduCam says (over email) that it's $2k NRE to find a 120 FOV lens :-( that is 1/9". Still don't quite understand why.

Depending on how much time/power it takes to take a picture and sleep again, there's a small chance that LEDs as motion sensors aren't necessary!


## Pinhole Lens
I *think* I can get away with a pinhole camera (no lens) as I don't have big light or focus requirements. That reduces a good bit of costs. However...
  * There could be too much blurring on the side of the view
  * To get greater than 90 degree field of view, I need a very thin pinhole. but I am thinking that I will still need a lens. Huaqiangbei lens vendors agree :-)
  * Excellent multiple part series on pinhole camera: https://www.scratchapixel.com/lessons/3d-basic-rendering/3d-viewing-pinhole-camera/how-pinhole-camera-works-part-1.html.
    * Note that point sources of light will not have a blurry edge even when aperture is wider.
![pinhole1](https://github.com/nolanhergert/HeadlightBlocker/assets/377502/9bf51f21-6bb1-4313-a741-0b185bea4f47)
![pinhole2](https://github.com/nolanhergert/HeadlightBlocker/assets/377502/ec2d5612-b70e-4f75-a7cb-4690d541954a)
![image](https://github.com/nolanhergert/HeadlightBlocker/assets/377502/5b3e9490-0c93-4063-843d-aeba4362a64b)

![focallength2](https://github.com/nolanhergert/HeadlightBlocker/assets/377502/5f221599-0851-4495-8282-defef1f6c39f)

  * Richardson Lucy deconvolution would work pretty well, but hopefully overkill for this as it has a bad runtime probably.  https://colab.research.google.com/drive/10uyKOHHd76sWMLA4pzvPKAMPy6P-95jy?usp=sharing

## Reball
Use dry solder paste and a stencil. Not too hard to do, and don't need solder balls! https://www.youtube.com/watch?v=IrvnWPoGU5s
  * Also tape chip onto back of stencil so it can't deform easily.

## Motion sensing
Use an LED in reverse polarity or forward polarity? I have notes and tests somewhere on this based on the Mitsubishi paper and the arduino sensor project (red is a decent color to use)

Scratch surface of LED once (up down once and left right once) in order to get alternating clear and scratched (diffused) lens that would hopefully give alternating amounts of light to led surface?