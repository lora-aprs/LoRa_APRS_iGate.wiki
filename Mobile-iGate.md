![PortableIgateInOperation](https://user-images.githubusercontent.com/3480859/186691939-47f6a4de-bb7e-4e23-a54c-88631a07a703.jpg)
Photo Courtesy Manuel Lausmann, DO3MLA

Mobiles LoRa APRS Igate by Manuel Lausmann DO3MLA
©Manuel Lausmann [YouTube Channel (German)](https://www.youtube.com/c/ManuelLausmann-Funkempfang) [Website](https://www.qsl.net/do3mla/)

Translated into English by Konrad Roeder WA4OSH

# Hardware / Software needed
(iGate Firmware von Peter Buchegger OE5BPA)
(Hardware: [TTGO T-Beam](https://amzn.to/3pvF3z6) V1 or V1,1)

# Why a mobile LoRa APRS iGate?
A mobile LoRa APRS iGate can provide iGate functionality anywhere there's a WiFi connection.  For example, take your iGate on your next SOTA hill climb, vacation, camping etc. with multiple stops.

# Configuration
Install the iGate [firmware](https://github.com/lora-aprs/LoRa_APRS_iGate) on the TTGO T-Beam, following the instructions from a [video](https://www.youtube.com/watch?v=-KdFQEaNC1k&t=670s) or a [PDF](http://mala-one.de/Lora-APRS/).  Then before flashing, make the recommended changes below.
Recommendation: Before starting the installation, perform a [GPS Reset](https://github.com/lora-aprs/TTGO-T-Beam_GPS-reset) on the TTGO T-Beam in order to prevent problems.

## Allow multiple AP's
It's recommended that a mobile LoRa APRS iGate is configure for several Wifi access points such as the Wi-Fi hotspot from the smartphone, mobile router, etc., so that you can avoid editing the configuration over and over again.  You can pre-load up to three SSID and password combinations onto the TTGO T-Beam.

Edit DATA > is-cfg.json and insert the SSID and password combinations for multiple APs into the code as shown in the figure below:
 
**Important!** When editing the JSON file, pay attention to each comma, bracket, curly bracket and other characters as well as the spacing.

![image](https://user-images.githubusercontent.com/3480859/186692317-188dcb57-329f-45dc-81bf-055af487c457.png)
Photo Courtesy Manuel Lausmann, DO3MLA

## Set the lat-lon source to come from the GPS
Edit DATA > is-cfg.json and set "use_gps" to true.  See the figure below:

![image](https://user-images.githubusercontent.com/3480859/186692529-3382783a-ed47-4fd7-a3b2-d2b95b038d6d.png)
Photo Courtesy Manuel Lausmann, DO3MLA

# That's it, that's all there is to do. 
The first run of the TTGO it can take up to 10min until the GPS has obtained a fix.

**Important!** Go outside to get good GPS reception.  The red LED next to the UBlox GPS chip should be blinking.  When all this is done, the current GPS position will be used to report the iGate location for every beacon transmission sent to the APRS server.

**Important!** The lat-lon position can appear to jump around a bit while jumping or hiking as well as during a standstill.  See the figure below:

![image](https://user-images.githubusercontent.com/3480859/186692739-e193a761-81ae-4c6e-9344-a30b3093ab09.png)

Photo Courtesy Manuel Lausmann, DO3MLA

The mobile iGate location does not track as quickly as a tracker, but it's fully able to update its location using the GPS.
![image](https://user-images.githubusercontent.com/3480859/188323583-7039a94e-ad22-45cf-a1c6-881490d2d53b.png)

