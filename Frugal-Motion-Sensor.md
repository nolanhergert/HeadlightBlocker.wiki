While for now it's very convenient to have a camera module as opposed to DIYing it with deconvolution of a photodiode array with a pinhole lens (might get to it at some point though) the camera draws a significant amount of current (40mA) when on. So, I need to have the camera shut off as long as possible to conserve power, but still need to detect when various things in the scene change, like:
  1. A new bright object has entered the scene
  2. The user's head has rotated
  3. A bright object has moved or changed size
  4. Stretch: #2 or #3, but figure out by how much...(no camera update needed)

While #1, #2, and #3 are fairly easily solvable with one light sensor and a pinhole lens, #4 is tricky, but required to get super low power use that enables a compact size.

## Cheap light sensing
What I want is a tiny, cheap, noise-resistant, sensitive (1-10 lux), high dynamic range (up to 100000 lux), and very-low-power method of sensing when the scene has moved in various ways. No big deal :)

The current method I'm looking into now:
https://claude.ai/share/64cca334-c386-47ca-a16a-22b1cc851f55
  * While being able to detect and track without the camera is nice, the problem is needing to avoid false negatives, where N objects move and you don't detect anything moving!
    * One option is to disambiguate different lights using flicker frequency
    * Might be able to use brightness as well, not sure.
    * At minimum 5 phototransistors. It was saying 2x2 wasn't enough to disambiguate two sources moving ... vertically? Not sure. More (>= 3x3?) is better in the sense that you don't have to trigger the camera as much, but practically it takes much more space if you are using 0603 phototransistors :smile: So, maybe 5?
  * Run the cheap moment/IPR check (simple hadamard matrix or better) every cycle as a fast pre-filter (near-zero cost), and only run the full Gauss-Newton fit (more cycles) when either (a) the moment check flags an anomaly, or (b) it's time for your periodic tracking update anyway. Trigger the camera when the converged fit residual stays above threshold, or when $J^TJ$'s conditioning goes bad (a near-singular Jacobian is itself informative — it's telling you "there might be two sources here I can't currently disambiguate," which is a legitimate, distinct reason to want a picture, separate from "something moved unexpectedly").

  * Want independent sensors as much as possible. Not that it's necessary, but it gives you the most information density. So split the FOV into different non-overlapping sections and give them to each pixel. However, it won't be perfect..your aperture size won't be perfect, the smd parts will vary in final position slightly, there are internal reflections, etc.
  * It will require a forward-pass gradient descent sort of solution. If only one sources moves or they all move together, it'll figure that out too. Recommends Gauss-Newton, Levenberg Marquardt, or CLEAN algorithm. Although wikipedia page for CLEAN says they've moved to maximum likelihood estimation too, interesting.
  * Minimize cross-talk between sensors by a black 3d print or some goop. Or physical spacing too...they don't need to be co-located.

Older notes:

  * Try to use LEDs instead of photodiodes. They are much smaller, cheaper, double as visible light emitters, and hopefully will be sensitive enough. <they aren't, see below. 200ms is too short to detect a dim light from far away>
    * Great article: https://learnmaketeachshare.org/sensors%20and%20circuits/2018/10/30/using-leds-to-measure-narrow-spectral-bands.html
    * Not sure if I want phototransistors though. Only $.02 and much more sensitive. But not sure I want that necessarily.
  * Reverse bias 
    * This increases the depletion region, making them more sensitive at the cost of increased (minimal) dark current. Not sure how much more sensitive yet over using no-bias. https://www.youtube.com/watch?v=KgKcbW77txY is a good intro video, as well as the solar panel IV curve explainer. 
  * Method: Reverse bias, then remove voltage on high side, and wait some time before reading their decreased voltage with an ADC.
    * Well-explained here: https://community.silabs.com/s/article/using-adc-to-measure-a-current-source-with-no-external-components?language=en_US
    * A higher-resolution variant than the MERL paper: Very Low-Cost Sensing and Communication Using Bidirectional LEDs. Another more detailed paper: A Low-cost Optical Sensing Device Based on Paired Emitter-detector Light Emitting Diodes
    * While this is much slower than using an op-amp, it's much lower power and looks to complete within 5ms or so for a dark scene, which is enough.
    * This is harder to do if you need to detect a comparatively dim source in a bright sunlit scene. I think requires increasing bit depth by oversampling.
  * Noise resistance
    * I am hearing the problem is the floating pin during decay. But I'm not sure.
    * I get pretty good results by having a "dark" LED (painted) that captures similar EMI due to placement and measures dark current and does temperature compensation. Although I don't think it's strictly necessary for the latter (I am just sensing motion on a 10s time scale), but probably there's a better solution for EMI.
  * Algorithm for determining motion
  * Algorithm for determining head movement amount (assuming constant scene)
    * Can't make perfectly precise sizes for pinhole lenses. So some amount of nonlinearity (small motion in center of sensor with imprecise hole size does *not* produce a change in brightness level), but other sensors will pick up on it.
    * Only need to solve the problem of optical flow between two adjacent frames. (how much angle did it move?). It won't jump a bunch.

### Required resolution
One of the problems is that one needs to distinguish between bright point-light sources and wider not-significantly-bright sources (highway sign). If your resolution is too low (or you don't get enough information from sub-pixel translation), then they look the same at lower resolutions.

As a reference, I took a 320x240 photo with my phone (90 degree FOV) of a AA flashlight about 15 feet away, focused on me, with minimum exposure. It shows up as a single point of value 200,200,200 (out of 255). Two of the nearby pixel values were 50,50,50, but the rest were 0s.

Additionally, on the question of the required photodiode size, my phone has a ~1um pixel size at a full frame resolution of 4000x3000, and has rgb filters on top of each pixel. So, roughly 10um would be a reasonable minimum (assuming I can get to similar photodiode performance in a custom process).

I'm not sure what it means yet. Probably I should test with a wider light source that is dimmer?

I'm also not sure yet if blurring / overlapping the pixels FOV is required to lower resolution (kinda like an insects compound eye)



### Firmware/electrical
#### GPIO reverse bias
Nice, as you can wait for decay while the microcontroller is asleep. Also, it's fairly robust to noise as the electromagnetic noise average is 0 long-term but very much not 0 short-term.
  * Reverse bias an LED or two before going to sleep. Set wakeup source to be those GPIO pins or a timer
  * On wakeup, check the source of the wakeup
  * Rotate amongst the LEDs that you go to reverse bias, so that you can continually detect light even though it takes 250ms for an individual LED to decay in worst-case darkness.

#### ADC reverse bias
Similar to above, except instead of waiting for GPIO to flip to negative, you can do an ADC reading after some time (50ms barely works) and see the 10 or 12-bit ADC value! Also works well! And doesn't require amplification and is still low power! And will probably have lower capacitance on real board with shorter wires, smaller LED, etc.

## Algorithm
To detect motion, I think the best way to do this is to have tiny pinholes on a dark surface covering the LEDs (such as black electrical tape for now) with the pinholes staggered on different relative spots for each LED. By having the holes roughly the size of the active LED surface and by changing the positions, you should be able to calculate motion with some precision by the change in sensed light on each LED.
![image](https://github.com/user-attachments/assets/74f5403b-bfa7-4023-ae18-a62e66fee277)

In the easy case, this produces a ring of uncertainty around the center of each sensor relative to the hole. You know the angle of displacement, but you don't know what direction it is! By having multiple sensors, you can trilaterate the solution (same as GPS or wireless relative signal strength calculation). 
  * Here is a nice paper: "An Algebraic Solution to the Multilateration Problem", https://ciis.lcsr.jhu.edu/lib/exe/fetch.php?media=courses:446:2016:446-2016-08:algebraicmultilaterationnorrdine.pdf. He recommends using Recursive-Least-Squares to more quickly update the results, but apparently that takes more computation, not sure.
  * Some rings are wider than others, depending on the size of your aperture relative to the sensor. If it's not perfectly the same size, then there are a number of angles that have the same brightness to the sensor.

However, this is further complicated by the fact that I am imaging a *scene*, with potentially multiple sources of light. Assuming a good camera picture at the start, I basically need to estimate what the scene *would* be on the sensor, from different angles. Maybe requires dumber gradient descent?

However note that this method doesn't replace having a camera. It still is really nice to have lens-focused pixels to accurately picture the scene with. And much more straightforward to use an already-done CMOS camera sensor for now.

### Calibration
Can do with cheap LEDs on a PCB, spread out. Much easier to control than a phone or LCD. Should be quite bright too. Can do through hole focused beam if necessary, but it should be necessary. 

I think just need to calibrate pinhole lenses and photodiode characteristics, right? Maybe the user can even do that initial calibration....

### Sensor

I also prefer LEDs over photodiodes as they come in 0402 sizes and are easily 1/10 the price. And I want multiple sensors for motion detection.

Let's use LEDs instead. 

#### LED measurements
**Don't plug in the microcontroller into a breadboard or have extra wires!** (or touch it) It adds ... capacitance? Something...it thinks there is light when there isn't.

I'm observing with a red 0805 led at 3.3V or 5V, not sure. Will be smaller on 1.0V, although can be higher with aperture.
| Situation | Lux | Time to GPIO toggle |
| -------- | ----- | ------- |
| Pitch black | .0001 | 250ms +/- .5ms |
| Pitch black with simulated headlight  | ?? | 150ms |
| Rear red lights on Model 3, not braking | 11 | ?? |
| Sunny/cloudy day inside  | 30 | 80ms +/- 2ms  |
| Pitch black Tesla Model 3 Daytime Running Lights ?? feet away | 40 | ?? |
| Pitch black Tesla Model 3 Headlights in beam 60 feet away, still painful! | 45 | ?? |
| Pitch black Tesla Model 3 Headlights in beam 30 feet away | 250 | ?? |
| Pitch black Tesla Model 3 Headlights in beam 10 feet away | 1500 | ?? |
| Direct sun | 100000 | 0.3 ms +/- .01ms |

I tried measuring the current generated in the forward current way, it was too small to measure with multimeter.

### Using ADC
Forward bias directly into adc pin on an arduino is very noisy. From 60 hz noise, etc. Also doesn't seem to be sensitive enough, somehow, even after averaging.

### LED Color
Based on testing with 5mm leds:
  * Red led is very responsive to red, green and a daylight LED light source, but not really blue. 
  * Green and blue were not sensitive at all to red light, but are somewhat responsive to bright daylight LED light.
  * I don't trust white, since it's actually a UV led with a phosphor in front that will convert UV to visible light. I don't imagine it works well in reverse :)

### Other Methods
It is theoretically possible to do this by having surface variations on the LED lens (similar to PIR fresnel lens), which will cast positionally-dependent shadows. You don't want matte, and on the other extreme one giant scratch isn't good either.
  * I did some tests by shining my phone LED onto the led and slightly rotating the microcontroller, to keep the source lighting constant but rotating the LED. It didn't look like there was significant change.
  * Plus the math is annoying

Dyneye did a custom camera chip. Crazy! >$10K today, and maybe ideal, but also rigid. Not sure about power draw yet either.
  * [An_Extremely_Low-Power_CMOS_Glare_Sensor.pdf](https://github.com/user-attachments/files/19996546/An_Extremely_Low-Power_CMOS_Glare_Sensor.pdf)
  * [low_power_glare_thesis.pdf](https://github.com/user-attachments/files/19996545/low_power_glare_thesis.pdf)

### Gyro
30 fps camera is .5mA average. Lowest gyro I can see is 3 mA minimum. So no way!
