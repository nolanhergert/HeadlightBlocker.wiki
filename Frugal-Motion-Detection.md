If you set up your code right, LEDs work as photodiodes.

A cheap way to implement it is to reverse bias the LED and wait for the floating pin voltage to drop to 0, as described in this MERL paper. Very Low-Cost Sensing and Communication Using Bidirectional LEDs. Another more detailed paper: A Low-cost Optical Sensing Device Based on Paired Emitter-detector Light Emitting Diodes

Importantly, you can cheaply (power-wise) do this work while the microcontroller is asleep. 
  * Reverse bias an LED or two before going to sleep. Set wakeup source to be those GPIO pins or a timer
  * On wakeup, check source
  * Rotate amongst the LEDs that you go to reverse bias, so that you can continually detect light even though it takes 250ms for an individual LED to decay in worst-case darkness.

If you want to also emit light, then some people add a current limiting resistor, although it should be fine if you just blink for a short time.

**Don't plug in the microcontroller into a breadboard or have extra wires!** (or touch it) It adds ... capacitance? Something...it thinks there is light when there isn't.

I'm observing with a red 0805 led at 3.3V or 5V, not sure. Will be smaller on 1.0V, although can be higher with aperture.
| Situation | Lux | Time to GPIO toggle |
| -------- | ----- | ------- |
| Pitch black | .0001 | 250ms +/- .5ms |
| Pitch black with simulated headlight  | ?? | 150ms |
| Sunny/cloudy day inside  | 30 | 80ms +/- 2ms  |
| Direct sun | 100000 | 0.3 ms +/- .01ms |

I tried measuring the current generated in the forward current way, it was too small to measure with multimeter.

## LED Color
While it'd be best to use a photodiode, I don't think I need to just yet. And they probably don't come in 0402 sizes and are easily 10X the price. And I want multiple sensors for motion detection, see below.

Let's use LEDs instead. Based on testing with 5mm leds:
  * Red led is very responsive to red, green and a daylight LED light source, but not really blue. 
  * Green and blue were not sensitive at all to red light, but are somewhat responsive to bright daylight LED light.
  * I don't trust white, since it's actually a UV led with a phosphor in front that will convert UV to visible light. I don't imagine it works well in reverse :)

# Detecting rotation / position change of point light source
## LEDs as Cameras
The use case is to detect if continue blocking the point source of the sun through a car or head rotation even though the lighting amount doesn't change.

I think the best way to do this is to have tiny pinholes on a dark surface covering the LEDs (such as black electrical tape for now) with the pinholes staggered on different relative spots for each LED. By having the holes roughly the size of the active LED surface and by changing the positions, you should be able to calculate motion with some precision by the change in sensed light on each LED.
![image](https://github.com/user-attachments/assets/74f5403b-bfa7-4023-ae18-a62e66fee277)

However note that this method doesn't replace having a camera. You still need a lot of pixels to accurately picture the scene with. And much more straightforward to use an already-done CMOS camera sensor for now.

### Other Methods I tried
It is theoretically possible to do this by having surface variations on the LED lens (similar to PIR fresnel lens), which will cast positionally-dependent shadows. You don't want matte, and on the other extreme one giant scratch isn't good either.
  * I did some tests by shining my phone LED onto the led and slightly rotating the microcontroller, to keep the source lighting constant but rotating the LED. It didn't look like there was significant change.

### Gyro
30 fps camera is .5mA average. Lowest gyro I can see is 3 mA minimum. So no way!
