# Xensiv DPS3xx Pressure Shield2Go and Kit2Go sensors

<table>
    <tr>
        <td rowspan=2>products</td>
        <td><img src="img/dps310.png" height="150"></td>
        <td><img src="img/dps368.png" height="150"></td>
    </tr>
</table>

The Xensiv DPS3xx series are miniaturized Digital Barometric Air Pressure Sensors with a high accuracy and a low current consumption, capable of measuring both pressure and temperature. The pressure sensor element is based on a capacitive sensing principle which guarantees high precision during temperature changes. The small package makes the DPS3xx ideal for mobile applications and wearable devices.

The internal signal processor converts the output from the pressure and temperature sensor elements to 24 bit results. Each unit is individually calibrated, the calibration coefficients calculated during this process are stored in the calibration registers. The coefficients are used in the application to convert the measurement results to high accuracy pressure and temperature values.

The result FIFO can store up to 32 measurement results, allowing for a reduced host processor polling rate. Sensor measurements and calibration coefficients are available through the serial I²C or SPI interface. The measurement status is indicated by status bits or interrupts on the SDO pin.

* Link to [Datasheet for the DPS310](https://www.infineon.com/dgdl/Infineon-DPS310-DS-v01_00-EN.pdf?fileId=5546d462576f34750157750826c42242)
* Link to [Product Page for the DPS310](https://www.infineon.com/cms/de/product/sensor/capacitive-pressure-sensor-for-consumer-applications/DPS310/productType.html?productType=5546d462525dbac4015312b96a743801)
* Link to [Datasheet for the DPS368](https://www.infineon.com/dgdl/Infineon-DPS368-DS-v01_00-EN.pdf?fileId=5546d46269e1c019016a0c45105d4b40)
* Link to [Product Page the DPS368](https://www.infineon.com/cms/en/product/sensor/barometric-pressure-sensor-for-consumer-applications/dps368/)

## Additional Information

<table>
    <th>
        <td>DPS310</td>
        <td>DPS368</td>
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

`Ensure that no voltage applied to any of the pins exceeds the absolute maximum rating of 4 V`

## Board types
The two variants of the DPS3xx series, the DPS310 and the DPS368 are placed each on either a Shield2Go or a
Kit2Go board. The Kit2Go versions include a XMC2Go microcontroller and can be used with the library without any
additional hardware. The Shield2Go need either a XMC2Go mcu or an adapter shield for a XMC or Arduino compatible mcu.

<table>
    <tr>
        <td rowspan=2>shield2go</td>
        <td><img src="img/dps310-shield2go.png" height="150"></td>
        <td><img src="img/dps368-shield2go.png" height="150"></td>
    </tr>
    <tr>
        <td style="test-align : center"><a href="https://www.infineon.com/cms/en/product/evaluation-boards/s2go-pressure-dps310/">XENSIV™ DPS310 Shield2Go</a></td>
        <td style="test-align : center"><a href="https://www.infineon.com/cms/en/product/evaluation-boards/s2go-pressure-dps368/">XENSIV™ DPS368 Shield2Go</a></td>
    </tr>
    <tr>
       <td rowspan=2>kit2go</td>
        <td><img src="img/dps310-kit2go.png" height="150"></td>
        <td><img src="img/dps368-kit2go.png" height="150"></td>
    </tr>
    <tr>
        <td style="test-align : center"><a href="https://www.infineon.com/cms/en/product/evaluation-boards/kit_dps310_2go/">XENSIV™ DPS310 Kit 2Go</a></td>
        <td style="test-align : center"><a href="https://www.infineon.com/cms/en/product/evaluation-boards/kit_dps368_2go/">XENSIV™ DPS368 Kit 2Go</a></td>
    </tr>
</table>

## Schematic of the DPS3xx Pressure Shield2Go and Kit2Go

All boards are by default set with the I2C interface. To change to the SPI interface you have to resolder the 0 Ohm resistors
to the SPI configuration (see pinout pictures).
This can be done by resolder the 0 Ohm resistor bridges R11, R12, R13, R14 to R21, R22, R23, R24 or vice versa.

For I2C the address can be changed by closing the J1 bridge which switches the I2C address from 0x77 to 0x76

Also the interrupt pin can be changed by changing the J2 pin to connect the INT/GPIO3 pin.

<img src="img/Schematic_DPS3xx.jpg" width=900>

## Pin Out of the DPS3xx Pressure Shield2Go

<img src="img/DPSxx_Pressure_Shield2Go_Pin_Out.png" width=900>

## Pin Out of the DPS3xx Pressure Kit2Go

<img src="img/DPS3xx_Pressure_Kit2Go_Pin_Out.png" width=900>

## Example with XMC 2Go

### for DPS3xx on Shield2Go boards
The Shield2Go form factor of the Shield2Go evaluation board is directly compatible with the [XMC2Go](https://www.infineon.com/cms/de/product/evaluation-boards/kit_xmc_2go_xmc1100_v1/) board

* Stack the DPS3xx Pressure Shield2Go board on top of the [XMC2Go](https://www.infineon.com/cms/de/product/evaluation-boards/kit_xmc_2go_xmc1100_v1/) as shown in the picture
* The additional pin on the left-top side (designated with NC) is left floating
* Using the [XMC-for-Arduino](https://github.com/Infineon/XMC-for-Arduino) Arduino integration, the Arduino library for the DPS3xx can be directly used

<img src="https://github.com/Infineon/Assets/blob/master/Pictures/DPS310_S2Go_w_XMC2Go.png" width=250>

### for DPS3xx on Kit2Go boards

For the Kit2Go version of the DPS3xx no further hardware is needed, just connect them via USB to you PC and install the [XMC-for-Arduino](https://github.com/Infineon/XMC-for-Arduino) Arduino integration. From there choose the XMC2Go as a microcontroller.

In all cases open one of the examples for the DPS3xx from `File – Examples` and select as board `XMC1100 XMC2Go`. Connect the boards to the PC and press the Upload button. Select the related COM port from `Tools – Port` and open the serial monitor with the set baud rate (see sketch/code with `Serial.begin(<BAUDRATE>);`)

## Important Warning

The DPS3xx has a maximum rating of 4 V. Third party boards with 5 V logic, e.g. the Arduino Uno, cannot be connected to the DPS3xx Pressure Shield2Go board directly, even if the power is connected to the 3.3 V pin as the interface lines, e.g. SDA/SCL, will still be driven by 5 V.

Please use appropriate level shifting for these boards with the Infineon MyIotAdapter or use the them together with the XMC2Go

<img src="https://github.com/Infineon/Assets/blob/master/Pictures/Warning_DPS310_Shield2Go.png" width=350>
