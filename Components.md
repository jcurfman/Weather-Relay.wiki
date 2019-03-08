## Adafruit Feather M0

[This Arduino based microprocessor](https://www.adafruit.com/product/3178) comes with an onboard RFM95 LoRa Radio tuned for the 900Mhz range. It sips power, is well documented, and has enough storage to handle the large sketch with which it is programmed for this project. 

A uFL antenna connector has been soldered to the board to allow for the addition of a larger, more capable omnidirectional [antenna](https://www.amazon.com/dp/B01FV1DBSA/). With the model linked, line of sight ranges of over 2.5km have been attained.

The LoRa Radio notably uses the SPI bus, and its chip select pin (8) needs to be brought high in order to properly deselect it.

## Adalogger Featherwing

[This board](https://www.adafruit.com/product/2922) adds both a microSD slot as well as an RTC, and is to be added to each station.

The microSD slot is used for local backup of all data on each station, in case of transmission failure or other fault. It relies upon the SPI bus, and thus may conflict with the LoRa Radio if not properly coded for. (This caused some issues during the initial implementation of the SD library.)

The RTC provides reliably accurate time, and much of the backbone of the mesh network coding relies upon it for both timing and the culling of duplicate messages via a Unixtime timestamp in each transmission. It relies upon the I2C bus with the address 0x68. 

## AM2315 Sensor

[This sensor](https://www.adafruit.com/product/1293) tracks humidity and temperature. It relies upon the I2C bus with the address 0x5C.

Some issues have arisen with regards to the accuracy of this sensor. It is hoped that calibration may remedy these issues. 

## MPL115A2 Sensor

[This sensor](https://www.adafruit.com/product/992) is being used to track barometric pressure. Additionally, it could be used for temperature readings. It relies upon the I2C bus with the address 0x60. 

## TSL2591 Sensor

[This sensor](https://www.adafruit.com/product/1980) is being used to track luminosity. It can measure both infrared and human visible light, which covers most solar output. It relies upon the I2C bus with the address 0x29.

## SparkFun Weather Meters

[This set of three](https://www.sparkfun.com/products/8942) sensors tracks wind and rain data. 

### Wind Vane

The wind vane consists of a resistor network, with up to two resistors being in contact at any given moment based on the direction of the vane. This acts like a voltage divider, and can be read in on an analog pin on the Feather in order to determine the direction. 

Notably, some trouble was had with the voltage dropping over the length of the cable on the sensor. It is believed this has been partially accounted for in the current code, however. The [Wind_Update.ino](https://github.com/jcurfman/Weather-Relay/blob/master/Test%20Sketches/wind_UPDATE.ino) sketch provides an example of the original expected output versus the modified output for the lower voltage. 

### Anemometer

This sensor measures wind speed. It is composed simply of a reed switch which closes once every rotation. One switch closure per second corresponds with a wind speed of 1.429 miles per hour. An interrupt has been written in order to properly track this, although additional work is required.

### Rain Gauge

This sensor is a tipping-bucket type of gauge, and is also simply composed of a reed switch which closes with each tip of the bucket. Each tip of the bucket corresponds with 0.011 inches of rain. Once more, an interrupt has been written in order to keep track of this. 