If you set up your code right, LEDs work as photodiodes.

A cheap way to implement it is to reverse bias the LED and wait for the floating pin voltage to drop to 0, as described in this MERL paper. Very Low-Cost Sensing and Communication Using Bidirectional LEDs. Another more detailed paper: A Low-cost Optical Sensing Device Based on Paired Emitter-detector Light Emitting Diodes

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

Let's use LEDs instead. Just based on testing, the red led is quite good, responsive to red, green and a daylight LED light source, but not really blue. Green and blue were not sensitive at all to red light, but are somewhat responsive to bright daylight LED light. Much better than green or blue. I don't trust white, since it's actually a UV led with a phosphor in front that will convert UV to visible light. I don't imagine it works well in reverse :)

# Detecting rotation / position change of point light source
## LEDs as Cameras
The use case is to continue blocking the point source of the sun through a car or head rotation even though the lighting amount doesn't change.

It is theoretically possible to do this by having surface variations on the LED lens (similar to PIR fresnel lens), which will cast positionally-dependent shadows. You don't want matte, and on the other extreme one giant scratch isn't good either.

I did some tests by shining my phone LED onto the led and slightly rotating the microcontroller, to keep the source lighting constant. It didn't look like there was significant change.

I think I will need either a bigger diode surface, some kind of checkerboard aperture, a special lens, or fall back to periodically updating the camera.

I'm going to just use a camera :) I did some drawing and math and getting a decent resolution wasn't pretty. Much more straightforward to use a camera.

### Gyro
30 fps camera is .5mA average. Lowest gyro I can see is 3 mA minimum. So no way!
