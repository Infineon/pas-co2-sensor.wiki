### Overview

In this quick tutorial we will go through one of the PAS CO2 sensor examples available using the Shield2Go or the Miniboard and the XMC microcontroller family in Arduino.

### Required experience

* Experience level: beginner 
* Basic computer user level
* Basic programming skills (C/C++)
* Basic soldering skills (recommended)

### Required Hardware

Name         | Picture |
---          |---      |
[PAS CO2 Sensor Shield2Go]() (Coming soon) | <img src="img/pas-co2-s2go-front.jpg" width=115> |
or [PAS CO2 Miniboard](https://www.infineon.com/cms/en/product/evaluation-boards/eval_pasco2_miniboard/)| <img src="img/pas-co2-miniboard.jpg" width=80> |
[XMC 2Go](https://www.infineon.com/cms/de/product/evaluation-boards/kit_xmc_2go_xmc1100_v1/) |<img src="img/xmc2go.jpg" height="50px"> |
Pin headers (included with the boards) |
Micro-USB to USB A cable |

### Required Software

* Windows 10
* [Segger J-Link](https://www.segger.com/downloads/jlink)
* [Arduino IDE](https://www.arduino.cc/en/main/software)
* XMC-for-Arduino (Installed with Arduino IDE)
* This library (Installed with Arduino IDE)

### Tutorial

#### Software Installation

0. **Install Arduino IDE**. If you are new to Arduino, please [download](https://www.arduino.cc/en/Main/Software) the program and install it first.

1. **Install XMC Board**. The official Arduino boards are already available in the Arduino software, but other third party boards as the Infineon XMC MCU based need to be explicitly included. Follow the instructions in the [link](https://github.com/Infineon/XMC-for-Arduino#installation-instructions) to add the XMC board family to Arduino. 

2. **Install the library**. In the Arduino IDE, go to the menu *Sketch > Include library > Library Manager*. Type **pas-co2-sensor** and install the library.

    <!-- <img src="img/ard-library-manager.png" width="500"> -->


#### Hardware Setup

For this example we are going to use the I2C serial interface. 

##### A. Shield2Go

If you are using the PAS CO2 Sensor Shield2Go, it just need to be stacked on the XMC 2Go microcontroller board. Be sure that that the corresponding solder jumper are set for I2C mode, and PSEL is pulled to GND. 
Check the [Shield2Go Manual]() (Coming soon) for complete details.

<!-- <img src="img/pas-co2-xmc2go-small.jpg" width="250"> -->

Then, simply connect it to the computer with the USB cable. 

##### B. Miniboard

In order to use the I2C interface we need to add a 10 Kohm pull-up resistors to the SDA and SCL lines, and a 12VDC voltage needs to be additionally provided to VDD12V pin. Connect the boards as shown in the following diagram:

<img src="img/xmc2go-miniboard-i2c-conn-diag.png" width="600">

Then, simply connect it to the computer with the USB cable. 

**Note** :warning: : If the pin headers provided are not press-fit you will need to solder them on the corresponding boards. Otherwise, use your preferred way of connecting the hardware. 

#### Ready To Go!

With everything ready now, we are going to upload and run one of the library examples. 

1. **Select the board**. 

    Once installed, you can select the one of the supported board from the menu *Tools > Board:...* and configure its parameters.

    Then we simply need to install the library to use it in your project:

2. **Include it in your sketch**. With the library installed in the Arduino IDE, you can include it from the menu "Sketch > Include Library > pas-co2-sensor". The header ``` #include <pas-co2-serial-ino.hpp> ``` will be added to your sketch. You can also open and test one of the examples provided in  *File > Examples > pas-co2-sensor*

    Open one of the examples: *File > Examples > pas-co2-sensor > serial-periodic*. 

    After selecting the board (Tools > Board > XMC1100 2Go*), and the proper COM port ( *Tools > Port*), the example sketch can be verified <img src="img/ard-verify-button.png" width="17"> and uploaded to the target <img src="img/ard-upload-button.png" width="17">. 

    Finally, we can check the monitor output <img src="img/ard-serial-button.png" width="17">. Do not forget to select the proper baudrate. You can blow in the sensor to see how the CO2 values change :) 

   <img src="img/ard-monitor-example.png" height="260px"> 



#### What's next!?

This is just the start :rocket: !

Find out more about the available API functions in the source code for the Serial API and Pulse API in the header files ```pas-co2-serial-ino.hpp``` and ```pas-co2-serial.hpp```,  and ```pas-co2-pulse-ino.hpp``` and ```pas-co2-pulse.hpp``` files respectively under the ```src``` folder. 
The corresponding ```.cpp``` files include Doxygen comments with the description and usage of each function, which is also available in html [here](https://infineon.github.io/pas-co2-sensor/doxygen/html/index.html).

And of course, don't forget to check out the available Arduino [examples](Ino-Examples) under the ```examples``` folder.

