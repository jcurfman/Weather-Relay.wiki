The basic setup for the weather relay system involve a single "hub" station, which acts as the director of the mesh network, and then any number of "nodes," or stations. The stations are designed to relay any message not intended for themselves once, thereby extending the effective range of the system. 

### The Hub

The [coding for the hub](https://github.com/jcurfman/Weather-Relay/blob/master/Feather_LoRa_Hub.ino) currently requires the number of stations it is to expect hard coded into the software. There are plans to fix this further into development.

A station class has been implemented in order to make tracking the data for each individual station easier. Each copy of the class has its own station id and data, and the main code iterates through each of them in turn. A simplified example of this can be seen in the [HubTest_3](https://github.com/jcurfman/Weather-Relay/blob/master/Test%20Sketches/HUBTEST_3.ino) file.

Additionally, an RTC is required for the hub. This is used for network timings and duplicate message prevention. This is currently the only additional hub component other than the Feather and its antenna. 

The setup mode currently sends out a request for station ID's, to which each station will only answer once. This allows the hub to build a list of station ID's which it can specifically address later. This mode is likely to see potentially significant revision further into development.

After acquisition of the required number of station ID's, the hub proceeds to iterate through the stations it has listed, requesting datasets using specific keywords. Currently the only information requested is dummy data, but this will be fleshed out as the stations are constructed and sensors attached. A getValue function was built in order to split the messages upon receipt, and is in used for both the Hub and Receive sketches. The requested data is then added to the specific instance of the station class. 

Currently, the hub also commands the stations to log their data to their microSD storage. This is a temporary measure for development. 