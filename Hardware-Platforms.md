### Summary - Quick Links

<table>
    <tr>
        <th><a href="#supported-sensor-boards">Supported Sensors</a></th>
        <th><a href="#supported-mcu-platforms">Supported MCU Platforms</a></td>
    </tr>
    <tr>
        <td><a href="#pas-co2-sensor-shield-2go">PAS CO2 Sensor S2Go</a></td>
        <td><a href="#verified-mcu-boards">Verified MCU Boards</a></td>
    </tr>    
    <tr>
        <td><a href="#pas-co2-sensor-standalone">PAS CO2 Sensor Stand-alone</a></td>
        <td></td>
    </tr>
    <tr>
        <td></td>
        <td><a href="#other-mcu-platforms">Other MCU Platforms</a></td>
    </tr>
</table>

### Supported Sensor Boards

#### PAS CO2 Sensor Shield2Go

<img src="img/pas-co2-s2go-front.jpg" width="300px">

<details>
    <summary><a name="pasco2shield2go"></a> More information about the PAS CO2 Sensor Shield2Go</summary>

<br>

* [Getting Started](Ino-Getting-Started). Check this Arduino getting started tutorial using this Shield2Go.
* [Quick Start Guide S2Go]() (Coming soon)(Arduino)

</details>

#### PAS CO2 Miniboard

<img src="img/pas-co2-miniboard.jpg" width="200px">

<details>
    <summary><a name="pasco2shield2go"></a> More information about the PAS CO2 Miniboard</summary>

<br>

* [Getting Started](Ino-Getting-Started). Check this Arduino getting started tutorial using this Miniboard.
* [Product page](https://www.infineon.com/cms/en/product/evaluation-boards/eval_pasco2_miniboard/#)

</details>

### PAS CO2 Sensor Stand-alone 

<img src="img/pas-co2-module.png" width="200px">

The library has been designed to support a complete software control of the sensor hardware interfaces. 

The essential UART, I2C, PWM and Interrupt interfaces are commonly directly connected (with the proper hardware interface circuitry) to the microcontroller. The rest of the configuration and power pins will usually be fixed by the hardware system design.

In this library, the possibility to control these interfaces by software from the controller is provided. The hardware must be configured conveniently between sensor and controller if the software control of such interfaces is required. 

#### Software Controlled Power

In order to enable/disable the 12V emitter or/and the 3.3V logic circuit power supplies, an electrically equivalent circuit to the switched option (1) of the diagram below needs to be implemented.

<img src="img/power-conn-diag.png" width="600px">

#### Serial Interface Software Controlled Selection

PSEL decides the serial protocol to be enabled in the sensor: I2C or UART. For I2C, the pin must to be pulled to ground. If UART is desired, PSEL needs to be connected to VDD.

In order to be able to control it by software, the following circuit configurations are suggested. 

<img src="img/psel-conn-diag.png" width="520px">

A pull-up will by default configure the sensor serial interface to UART if no software control instance is provided in the library. While a pull-down resistor will by default set the serial interface to I2C.

During the sensor initialization, the software will automatically set the appropriate value of PSEL depending on the higher level API serial interface selection.

##### TX and SDA Shared Pin :warning:

Please, be aware that the TX and SDA are the same pin in the PAS CO2 sensor module. The I2C requires pull-ups in the SDA and SCL lines to work. While the UART lines usually do not require it. It should still be fully functional with that pull-up resistor, and that will allow the serial interface to be selectable via software. But keep into considerations the limitations of the serial physical interfaces of your hardware and MCU ports capabilities and configuration options. 

##### Run-time Configurability Limitations :warning:

One remark which is important here is that selection of serial interface (through PSEL) is configured and fixed during the sensor power-up (or power-on reset).
Therefore, the PSEL voltage level needs to be set to its desired value before VDD3.3 is enabled. 

Consequently, if no VDD3.3 software controllable instance is available to the library, the sensor logic will be typically powered up when the main hardware system is powered up. If no other mechanism to avoid this is implemented, the sensor software initialization on the microcontroller will occur after the sensor is powered up. And the PSEL value defining the sensor configuration will have been already taken from that available during the sensor power-up event. 

**Thus, in the absence of VDD3.3 software controllable implementation, PSEL is actually not software controllable by the library (even if the PSEL GPIO interface is provided)**.

The developer must be aware of the imposed hardware configuration, and therefore use from the library the adequate interfaces. For example, if PSEL is hardwired to GND, any attempt of using the UART communication between sensor and controller will be futile, and end up in an interface error.

#### PWM Software Controlled Enablement

PWM_EN enables or disables the PWM output of the sensor. In order to be able to control it by software, the following circuit configurations are suggested: 

<img src="img/pwmen-conn-diag.png" width="530px">

A pull-up will by default disable the PWM output if no software control instance is provided in the library. While a pull-down resistor will by default enable the PWM output.

In principle, this output type will be used in the absence of a serial interface. Nevertheless, the sensor and the core library supports keeping both interfaces enabled. For the core library API, the getCO2() function will always opt for serial retrieval of the CO2 concentration value if the serial interface is available.

<details>
    <summary><a name="pasco2shield2go"></a> More information about the PAS CO2 Sensor Stand-alone module</summary>

<br>

* [Product website](https://www.infineon.com/cms/en/product/sensor/co2-sensors/)
* [PAS CO2 Sensor Documentation](https://www.infineon.com/cms/en/product/sensor/co2-sensors/?gclid=CjwKCAjwz_WGBhA1EiwAUAxIce7KwQ3A1gGkj3mH2khvUVBCpifVZVazzWuLj0MNeNjxWFjOZPBJ0RoCSjcQAvD_BwE&gclsrc=aw.ds#!documents)
* [PAS CO2 Sensor Datasheet](https://www.infineon.com/dgdl/Infineon-EVAL_PASCO2_SENSOR-DataSheet-v01_00-EN.pdf?fileId=5546d462758f5bd10175934ec4215c6a)

</details>

### Supported MCU Platforms

#### Verified MCU Boards

The library examples have been built and successfully executed on the following hardware platforms:

MCU Platforms |
---           |
[XMC 2Go](https://www.infineon.com/cms/en/product/evaluation-boards/kit_xmc_2go_xmc1100_v1/) | 
[XMC4700 Relax Kit for 5V Shields](https://www.infineon.com/cms/en/product/evaluation-boards/kit_xmc47_relax_5v_ad_v1/) |
<!--[Arduino Uno Rev3](https://store.arduino.cc/arduino-uno-rev3) | -->

<br>
<details>
  <summary>Shield2Go Adapter for Uno Boards</summary>

<br>

The Shield2Go form factor is designed to be stacked directly into the XMC 2Go microcontroller board. The [MyIoT Adapter Shield](https://www.infineon.com/cms/en/product/evaluation-boards/my-iot-adapter/) can be used to attach the Shield2Go with any Arduino UNO hardware compatible boards. 

<img src="img/xmc2go.jpg" height="70px"><img src="https://www.infineon.com/export/sites/default/media/products/Microcontrollers/devel_tools_SW/XMC1100_Boot-Kit.jpg_620533323.jpg" height="120px">

<img src="https://www.infineon.com/export/sites/default/_images/product/evaluation-boards/Shield2Go_Adapter_board_top_view.jpg_1889680109.jpg" width="150px">

Check the [Quick Start Guide](https://www.infineon.com/dgdl/Infineon-quick_starter_guide-Shield2Go_MY_IoT_Adapter-GS-v01_00-EN.pdf?fileId=5546d462677d0f460167bbdbd8521af9) for the complete information and pinout diagram of the MyIoT adapter.
</details>

#### Other MCU platforms 

The library is developed for easy portability to any general purpose microcontroller platforms.
The supported software frameworks already allow the usage of multiple microcontroller evaluation boards. 

If still not supported, please check the [Porting Guide](Porting-Guide) to integrate the library in your custom software framework and hardware platform.


