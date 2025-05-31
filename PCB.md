# Microcontroller 
Thinking of going with PY32F002/3 for cost (<$.20), size (3x3mm), and 1uA sleep. No external parts, other than decoupling caps. Crazy. For now evaluating with the more expensive PY32F030 chip, only $.10 more. No DMA though.

Another option is ST's version of the chip, which starts at $.85 and has lower power sleep, among other things. 
STM32G031G8U6

Another option is CH570. Although I don't think I need or want the bluetooth and the GPIO is low (12), it's only $.20 and has low sleep still (.3uA), has USB, more ram and flash. Not sure on wakeup time, ECC / DMA / WDG support. Generally less documented and supported than STM32 ecosystem, but maybe that's ok.

# Power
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

