The CHUCK is basically a Un*x computer with an ARM core. The OS is very similar to Android, but you can only access it through a shell.

It is also used on the Bebop drones. Recommended reading: [Bebop Hacking guide (PDF)](https://github.com/uavpal/disco-docs/raw/master/Bebop_Hacking_guide_1.6.pdf).

## Getting into the shell prompt
* turn Disco on
On firmware > 1.7.0:
* double-press the power button; first press is blinks green, second it blinks purple-blue-purple-blue
* connect to Disco's wifi
* telnet to 192.168.41.1

Read on:
> [manipulating CHUCK firmware](manipulating-CHUCK-firmware)

## Network ports
* 21
* 51
* 8888
?

## USB ports
The right USB-port supports OTG without issues.
> left USB port does not seem to power devices - UNLESS you plug USB hub into it?

The USB-ports are Micro-USB AB; they are a tiny bit larger than micro B, because they are missing the chamfer. They are backwards compatible but feel less tight. This is especially a problem when flying with a Disco4g-modem connected.

Kristian @ slack:
>it is part number 475890001 or 475891001 from molex (identical parts)
>https://www.molex.com/pdm_docs/sd/475890001_sd.pdf
>https://www.molex.com/pdm_docs/sd/475891001_sd.pdf

## Boards

There are three circuit boards in the CHUCK:

### Main board

#### Top view
[![Top view of main board](https://raw.githubusercontent.com/uavpal/disco-docs/master/pcb/chuck-top-thumb.jpg)](https://raw.githubusercontent.com/uavpal/disco-docs/master/pcb/chuck-top.jpg)

#### Components

* RAM (U200): 2 x [Nanya NT5CC128M16JR-DI](https://www.nanya.com/en/Product/4114/NT5CC128M16JR-DI) 2Gbit DD3 DRAM
* Air speed sensor (U1003): [TE MS4515DO](https://www.te.com/global-en/product-CAT-BLPS0001.html) pressure transducer
* Wifi chip (U700): [Broadcom BCM43525](https://www.broadcom.com/products/wireless/wireless-lan-infrastructure/bcm43525) 3x3 11ac Dual-band Radio

#### Bottom view
[![Bottom view of main board](https://raw.githubusercontent.com/uavpal/disco-docs/master/pcb/chuck-bottom-thumb.jpg)](https://raw.githubusercontent.com/uavpal/disco-docs/master/pcb/chuck-bottom.jpg)

#### Components

* Main CPU (U1): Parrot P7 custom chip with ARMv7 core and Mali400 GPU
* Co-processor (U obscured): Parrot P7MU: Holds ADC, temperature sensor etc.
* eMMC (U1300): [Kioxia THGBMJG8C2LBAIL](https://business.kioxia.com/en-us/memory/mlc-nand/emmc.html) 32GB
* Flash ROM (U obscured): [Kioxia TC58BYG0S3HBAI6](https://business.kioxia.com/en-us/memory/detail.TC58BYG0S3HBAI6.html) 1 Gbit SLC NAND memory
* USB hub (U602): [Microchip/SMSC USB2442](http://ww1.microchip.com/downloads/en/devicedoc/00001726b.pdf) 2-Port USB 2.0 Hi-Speed Hub Controller (but boot log says [USB82512](https://www.microchip.com/wwwproducts/USB82512)?)
* IMU (U1004 & U1005): 2 x [Invensense MPU-6050](https://invensense.tdk.com/products/motion-tracking/6-axis/mpu-6050/) Six-Axis (Gyro + Accelerometer) MEMS MotionTracking Device
* Ultrasonic transducer (U1001): Model unknown

#### Attached components

* Front camera: [ON Semiconductor MT9F002](https://www.onsemi.com/pub/Collateral/MT9F002-D.PDF) 1/2.3‐inch 14 Mp CMOS Digital Image Sensor
* Down camera: [ON Semiconductor MT9V117](https://files.niemo.de/aptina_pdfs/MT9V117_Data_Sheet.pdf) 1/6-inch 0.3 Mp CMOS Digital Image Sensor

### BLDC board

#### Top view
[![Top view of BLDC board](https://raw.githubusercontent.com/uavpal/disco-docs/master/pcb/bldc-top-thumb.jpg)](https://raw.githubusercontent.com/uavpal/disco-docs/master/pcb/bldc-top.jpg)

#### Components

* CPU (U101): [Cypress CY8C3445AXI-104](https://www.cypress.com/part/cy8c3445axi-104) 8-bit System-on-Chip with Intel 8051 core
* Fuse (F2): Fuse on the power line to the main board

#### Bottom view
[![Bottom view of BLDC board](https://raw.githubusercontent.com/uavpal/disco-docs/master/pcb/bldc-bottom-thumb.jpg)](https://raw.githubusercontent.com/uavpal/disco-docs/master/pcb/bldc-bottom.jpg)

### GPS board

#### Top view
The top of the GPS board is just the GPS antenna.

#### Bottom view
[![Bottom view of GPS board](https://raw.githubusercontent.com/uavpal/disco-docs/master/pcb/gps-bottom-thumb.jpg)](https://raw.githubusercontent.com/uavpal/disco-docs/master/pcb/gps-bottom.jpg)
