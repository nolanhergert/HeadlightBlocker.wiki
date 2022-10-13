## Glare reduction

### Blocking the light!
Won't work
  * Sunglasses, darken everything else too
    * LCD screen, same problem. The minimum transmissibility is too low, even with a monochrome screen (below). Although they can make the light go black! 
    * Electrochromic/photochromic (color) and polymer dispersed liquid crystal (smart film, diffuses) might work due to much higher transmissivity, but need an addressable display form in mass quantities. I don't have the budget yet. From Dynamic Eye and "Chris Mullin": https://www.dyneye.com/night-glasses
![image](https://user-images.githubusercontent.com/377502/195386036-9b4d682c-42bf-4f81-9dad-5ee2a0fe4e36.png)
    * Another one is welding-helmet-style? Not sure why this one is $250, other than it's portable and maybe higher resting transmissivity. https://e-tintproducts.com/product/ctrl-ts3/


![image](https://user-images.githubusercontent.com/377502/194918979-e56f8390-7ff5-4e31-ac7c-a3fe4976dc4d.png)

Something physical blocking just the headlights would work though. As long as you can move it fairly quickly
![eye_blocking](https://user-images.githubusercontent.com/377502/194919454-6c598661-0a5c-40ba-b79f-1eb6560aff26.jpg)


### Computer Vision
Current plan is to have just one camera facing the driver, detecting when the obstacle is no longer blocking the face and moving it to keep it on the eyes.
  * Probably will want a "nose gap", since the side of the face is dark! (can't detect off by x and y).
    * <strikethrough>However, a nose gap at one foot distance is going to let light in, darn.</strikethrough> Nevermind, seems to work great?! More testing and thought needed. If can't use nose gap, then can't look at face reliably and need to do more robust control with a front-facing camera.
  * Will it fail with super dark skin? I can still detect the whites of the eyes, but I really need to detect the car motion. Maybe need a front-facing camera too for better control.
  * Tracking: Most do some kind of optical flow. Might want to implement LK tracking by hand using this? https://github.com/tovask/ESP32-CAM. Eyes and mouth would be good
    * ESP-DL image functions: https://github.com/espressif/esp-dl/blob/9fe4b60f4d0bbf6b702d7a053edd00ab81b18a4a/include/image/dl_image.hpp. Might want ESP-WHO.



### Mounting
Won't work
  * Something that hangs down from sunvisor. Too close to eyes and difficult to stop from swaying
  * Double jointed arm. Might work, but needs to be strong-ish to support weight and potentially needs to be really long. Plus you need to mount a servo in the middle somewhere...annoying!
  * 2D stage like etch a sketch or 3D printer. I mean, it'll *work* but it requires a rail on the y axis far side, which is super annoying. Can't simplify it.

#### Art drawing bot
Except with 3 lines instead of 2, in a y shape. This *should* work...

##### Lego test
https://stackoverflow.com/questions/63658480/how-can-mindstorms-ev3-communicate-with-my-pc-via-bluetooth

##### Mounting
Suction cups would work well though. They allow you to tighten the line perfectly!
  * Do I need a bearing, or can I get away with no bearing and just a groove in the middle? (https://www.amazon.com/Hyamass-Plastic-Suction-without-Diameter/dp/B076ZCBVBS)
    * I don't think I need a bearing just yet...If I do need them, v groove bearings look like what I want
  * Go 3D! Make the back line pass behind the blocking object. Bend the wire in the dollar tree suction cups to give, say, 1 cm of z depth. https://www.dollartree.com/tool-bench-suction-cup-hooks-9ct-packs/196952 

##### Motors
Would like to run the system on 5V only. Need ~500 RPM, 10 rotations per second.
  * *might* rule out steppers, since you can't overdrive them, but a larger stepper might work.
  * Geared down DC motors would work, but the brushes wear out over time and maybe sound like servos.
  * String needs to be an equal radius on the pulley...