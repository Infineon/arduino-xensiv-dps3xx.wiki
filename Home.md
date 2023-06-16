# XENSIV™ DPS3xx Digital Pressure Sensor Series
Arduino Library DPS310 and DPS368 Shield2Go and Kit 2Go.

## Product Overview

<table>
    <tr>
        <td><img src="img/dps310.png" height="150"></td>
        <td><img src="img/dps368.png" height="150"></td>
    </tr>
</table>

The XENSIV™ DPS3xx series are miniaturized digital barometric air pressure sensors with a high accuracy and a low current consumption, capable of measuring both pressure and temperature. The pressure sensor element is based on a capacitive sensing principle which guarantees high precision over temperature changes. The small package makes the DPS3xx series ideal for mobile applications and wearable devices.

The internal signal processor converts the output from the pressure and temperature sensor elements to 24 bit values. Each unit is individually calibrated. The calibration coefficients calculated during this process are stored in the calibration registers. The coefficients are used in the application to convert the measurement results to high accuracy pressure and temperature values.

The result FIFO can store up to 32 measurement results, allowing a reduced host processor polling rate. Sensor measurements and calibration coefficients are available through the serial I²C or SPI interface. The measurement status is indicated by status bits or interrupts on the SDO pin.

## Useful Links

### DPS310
* [Datasheet](https://www.infineon.com/dgdl/Infineon-DPS310-DS-v01_00-EN.pdf?fileId=5546d462576f34750157750826c42242)
* [Product Page](https://www.infineon.com/cms/de/product/sensor/pressure-sensors/pressure-sensors-for-iot/dps310/)
* [Product Page Shield2Go](https://www.infineon.com/cms/en/product/evaluation-boards/s2go-pressure-dps310/)
* [Product Page Kit 2Go](https://www.infineon.com/cms/de/product/evaluation-boards/kit_dps310_2go/)

### DPS368
* [Datasheet](https://www.infineon.com/dgdl/Infineon-DPS368-DS-v01_00-EN.pdf?fileId=5546d46269e1c019016a0c45105d4b40)
* [Product Page](https://www.infineon.com/cms/de/product/sensor/pressure-sensors/pressure-sensors-for-iot/dps368/)
* [Product Page Shield2Go](https://www.infineon.com/cms/en/product/evaluation-boards/s2go-pressure-dps368/)
* [Product Page Kit 2Go](https://www.infineon.com/cms/de/product/evaluation-boards/kit_dps368_2go/)

## Product Comparison

<table>
    <th>
        <td><b>DPS310</b></td>
        <td><b>DPS368</b></td>
    </th>
    <tr>
        <td>Resolution</td>
        <td>±0.005 hPa (equating to ±5 cm)</td>
        <td>±0.002 hPa (equating to ±2 cm)</td>
    </tr>
    <tr>
        <td>Fifo</td>
        <td>up to 32 pressure/temperature measurements</td>
        <td>up to 32 pressure/temperature measurements</td>
    </tr>
    <tr>
        <td>Relative accuracy</td>
        <td>±0.06 hPa (or ±0.5 m)</td>
        <td>±0.06 hPa (or ±0.5 m)</td>
    </tr>
    <tr>
        <td>Pressure operation range</td>
        <td>300 – 1200 hPa</td>
        <td>300 – 1200 hPa</td>
    </tr>
    <tr>
        <td>Temperature accuracy</td>
        <td>±0.5°C</td>
        <td>±0.5°C</td>
    </tr>
    <tr>
        <td>Avg. current consumption</td>
        <td>3.0 µA</td>
        <td>1.7 µA</td>
    </tr>
    <tr>
        <td>Min. current consumption </td>
        <td></td>
        <td>0,5 µA @1Hz sampling rate</td>
    </tr>
    <tr>
        <td>Interface</td>
        <td>I2C (default) and SPI</td>
        <td>I2C (default) and SPI</td>
    </tr>
    <tr>
        <td>Additional</td>
        <td></td>
        <td>Water resistant down to 50m for 1min</td>
    </tr>
</table>
:warning: Ensure that no voltage applied to any of the pins exceeds the absolute maximum rating of 4 V.

## Board Types
Both, the DPS310 and the DPS368 are available as Shield2Go breakout board or as Kit 2Go including a XMC1100 microcontroller.

<table>
    <tr>
        <td rowspan=2>Shield2Go</td>
        <td><img src="img/dps310-shield2go.png" height="150"></td>
        <td><img src="img/dps368-shield2go.png" height="150"></td>
    </tr>
    <tr>
        <td style="test-align : center"><a href="https://www.infineon.com/cms/en/product/evaluation-boards/s2go-pressure-dps310/">XENSIV™ DPS310 Shield2Go</a></td>
        <td style="test-align : center"><a href="https://www.infineon.com/cms/en/product/evaluation-boards/s2go-pressure-dps368/">XENSIV™ DPS368 Shield2Go</a></td>
    </tr>
    <tr>
       <td rowspan=2>Kit 2Go</td>
        <td><img src="img/dps310-kit2go.png" height="150"></td>
        <td><img src="img/dps368-kit2go.png" height="150"></td>
    </tr>
    <tr>
        <td style="test-align : center"><a href="https://www.infineon.com/cms/en/product/evaluation-boards/kit_dps310_2go/">XENSIV™ DPS310 Kit 2Go</a></td>
        <td style="test-align : center"><a href="https://www.infineon.com/cms/en/product/evaluation-boards/kit_dps368_2go/">XENSIV™ DPS368 Kit 2Go</a></td>
    </tr>
</table>

## Schematic of the DPS3xx Series Shield2Go and Kit 2Go

All boards are by default using the I2C interface. To change to the SPI interface you have to resolder the 0 Ohm bridges
to the SPI configuration (see respective pinout diagram).

The I2C address can be changed from `0x77` to `0x76` by closing the J1 bridge. This is required to use two sensors on one I2C bus.

ℹ️ **Important:** In order to use the interrupt functionality on the Kit 2Go the solder bridge J2 needs to be closed first.

<img src="img/Schematic_DPS3xx.jpg" width=900>

## Pinout Diagram of the DPS3xx Pressure Shield2Go

<img src="img/DPSxx_Pressure_Shield2Go_Pin_Out.png" width=900>

## Pinout Diagram of the DPS3xx Pressure Kit 2Go

<img src="img/DPS3xx_Pressure_Kit2Go_Pin_Out.png" width=900>

## Example with XMC 2Go

### DPS3xx on Shield2Go Boards
The Shield2Go form factor of the Shield2Go evaluation board is directly compatible with the [XMC2Go](https://www.infineon.com/cms/de/product/evaluation-boards/kit_xmc_2go_xmc1100_v1/) board

* Stack the DPS3xx Pressure Shield2Go board on top of the [XMC2Go](https://www.infineon.com/cms/de/product/evaluation-boards/kit_xmc_2go_xmc1100_v1/) as shown in the picture
* The additional pin on the left-top side (designated with NC) is left floating
* Using the [XMC-for-Arduino](https://github.com/Infineon/XMC-for-Arduino) Arduino integration, the Arduino library for the DPS3xx can be directly used

<img src="https://github.com/Infineon/Assets/blob/master/Pictures/DPS310_S2Go_w_XMC2Go.png" width=250>

### DPS3xx on Kit 2Go Boards

For the Kit 2Go version of the DPS3xx no further hardware is needed, just connect them via USB to your computer and install the [XMC-for-Arduino](https://github.com/Infineon/XMC-for-Arduino) Arduino integration. From there choose the Infineon XMC1100 XMC2Go as board.

### Run the Example
After installing the library in your Arduino IDE open one of the examples for the DPS3xx from `File –> Examples`. Connect your microcontroller to the computer and upload the example. Select the related COM port from `Tools –> Port` and open the serial monitor with the set baud rate (see sketch/code with `Serial.begin(<BAUDRATE>);`)

## Important Warning

The DPS3xx has a maximum rating of 4 V. Third party boards with 5 V logic, e.g. the Arduino Uno, cannot be connected to the DPS3xx Pressure Shield2Go board directly.

Please use appropriate level shifting for these boards - for example using the Infineon [My IoT Adapter](https://www.infineon.com/cms/de/product/evaluation-boards/my-iot-adapter/).

<img src="https://github.com/Infineon/Assets/blob/master/Pictures/Warning_DPS310_Shield2Go.png" width=350>
