# Microcontroller 
Thinking of going with PY32F002/3 for  No DMA though.

Another option is ST's version of the chip, which starts at $.85 and has lower power sleep, among other things. 



### PY32F003
DMA can't access GPIO (M0+), I'm out. Cost (<$.20), size (3x3mm), and 1uA sleep. No external parts, other than decoupling caps. Crazy. For now evaluating with the more expensive PY32F030 chip, only $.10 more.
### STM32G031G8U6
Great specs, but doesn't support DMA access to GPIO. I'm out.
### CH570
#### Positives
* QFN 20 pin package
* $.20
* USB
* DMA, watchdog timer
* BLE, but don't need it

#### Negatives
* "Off" is still only .3uA
* Less documentation / support
* Low GPIO, 12.

### STM32F
About the same price as STM32G03 and in QFN, but only has max sleep of .3uA

# Power
## Charger
Sander uses TP4102. https://www.youtube.com/watch?v=6JB44BEusMw&list=PLWI-vat9iWwelkCKx7yM97yTY0G4xne3Q&index=27

Hearing good things about aw32001. I2C sets everything. Lots of knobs including final charging voltage. And should be low quiescent current (<1ua) and provides a battery free power source too (doesn't discharge battery if you use it while plugged in). https://www.lcsc.com/product-detail/C5125890.html. There are beefier ones too.

Nice buck/boost synchronous one. Cheap ($.05!?), BGA package, 1.5A limit, I2C control! However, more parts required. https://www.lcsc.com/product-detail/C691404.html. 
  * More expensive one ($.50), similar. something something. https://www.lcsc.com/product-detail/C5162559.html
## Battery
### Lithium Ion Capacitor
Very size concious. I was able to get some 0613 (6mm x 13mm) LIC from CDA, but there are some companies that go down to 0307 apparently, half the size! Not sure what cost is yet, but maybe for rev 2. Same spec different companies.
  * [szgscap_lic_tiny.pdf](https://github.com/user-attachments/files/17642017/szgscap_lic_tiny.pdf)
  * [(CapSolution) CS LIC Catalog_200104.pdf](https://github.com/user-attachments/files/17642020/CapSolution.CS.LIC.Catalog_200104.pdf)
  * [YMin SLX LIC](https://github.com/user-attachments/files/18245539/ymin_slx_tiny_lic.pdf) (some are stocked at LCSC!)

### Lithium Ion Battery

#### LIR series
![image](https://github.com/user-attachments/assets/c005de69-4733-4c48-b467-39b50ae57e9e)

Surprisingly low mAh!

#### Airpod form factor (cylindrical)

## Sleep states


![image](https://github.com/user-attachments/assets/d13cbd5c-c1f4-4f1e-831f-a5500612fbcc)

