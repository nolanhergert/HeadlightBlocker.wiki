# Microcontroller 
Thinking of going with PY32F002/3 for cost (<$.20), size (3x3mm), and 1uA sleep. No external parts, other than decoupling caps. Crazy.

## Sleep states
![image](https://github.com/user-attachments/assets/d13cbd5c-c1f4-4f1e-831f-a5500612fbcc)


## Low power GPIO shift output to LCD controllers w/ clock
SPI nor USART is available in stop mode. Min power draw in sleep is ~100uA with only 32Khz clock, so getting it over with quickly, hopefully at 1Mhz at 1mA draw, is preferable. Might as well use CPU (in run mode) for now, since it's simple. Bit shifts take clock cycles, but want to save on ram space too.
```
#define OFFSET_CLOCK 2
#define OFFSET_DATA1 1
#define OFFSET_DATA0 0
// Assume clock, data1, data0 on lower 3 bits
// Data0 and data1 are each 80 bits long, composed of 3 uint32s.
// Shift data in
for i in range(3):
  for j in range(32):
    GPIOC_ODR &= (~0x7);
    GPIOC_ODR |= (1 << OFFSET_CLOCK) | (((data1[i] >> j) & 1) << OFFSET_DATA1) | (((data0[i] >> j) & 1) << OFFSET_DATA0);
```

## Fast GPIO input from camera

