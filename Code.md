The basic setup for the weather relay system involve a single "hub" station, which acts as the director of the mesh network, and then any number of "nodes," or stations. The stations are designed to relay any message not intended for themselves once, thereby extending the effective range of the system. 

### The Hub

The [coding for the hub](https://github.com/jcurfman/Weather-Relay/blob/master/Feather_LoRa_Hub.ino) currently requires the number of stations it is to expect hard coded into the software. There are plans to fix this further into development.

A station class has been implemented in order to make tracking the data for each individual station easier. Each copy of the class has its own station id and data, and the main code iterates through each of them in turn. A simplified example of this can be seen in the [HubTest_3](https://github.com/jcurfman/Weather-Relay/blob/master/Test%20Sketches/HUBTEST_3.ino) file.

Additionally, an RTC is required for the hub. This is used for network timings and duplicate message prevention. This is currently the only additional hub component other than the Feather and its antenna. 

The setup mode currently sends out a request for station ID's, to which each station will only answer once within a given interval. This allows the hub to build a list of station ID's which it can specifically address later. This mode is likely to see potentially significant revision further into development.

After acquisition of the required number of station ID's, the hub proceeds to iterate through the stations it has listed, requesting datasets using specific keywords. An array of these keywords is iterated through, and once received the data is sorted into the proper class variable based upon that keyword. A getValue function was built in order to split the messages upon receipt, and is in used for both the Hub and Receive sketches. In order to get around a limitation regarding floats and the implementation of the sprintf function in Arduinos, these variables are multiplied by a given value before transmission and then divided back down by the same value upon receipt by the hub. 

Currently, the hub and station are both programmed to take a 30s pause in operations every five minutes in order for the stations to save their data to the local microSD card. This requires the RTC's on each station and the hub to be in sync. (This should be true regardless, but is a concern to consider.) This pause is done because the microSD card reader and the radio are both on the same SPI bus, and as such cannot operate simultaneously. The radio must therefore be briefly disabled for the SD card write. 

### The Station

A fairly large portion of [the station code](https://github.com/jcurfman/Weather-Relay/blob/master/Feather_LoRa_Receive.ino) is devoted to setting up the radio, sensors and Adalogger Featherwing, as well as a set of global variables. 

The setup portion of the sketch runs through quick checks of the components. If the radio or RTC fail their checks, the sketch will halt. Other sensors will not halt the program, but will be coded to throw an error if queried. Additionally, interrupts are attached and started for both the rain and wind speed sensors. 

The main loop of the sketch updates the RTC time and waits for receipt of a transmission on the LoRa Radio. Upon receipt, the message is split into its constituent parts using the getValue function that was mentioned above. The message is checked for station ID and timestamp- if the timestamp corresponds with a previous transmission, the message is ignored. After this check, if the station ID is not that of the receiving station, the station will rebroadcast the message once. Otherwise, the message is for that specific station. From there, the command contained within the message is read, which determines the action the station takes. For most sensors, that entails simply reading the requested data and transmitting that data back to the hub. 

Several functions have been written for tasks which are repeatedly called, including data transmission, logging, and interrupts.