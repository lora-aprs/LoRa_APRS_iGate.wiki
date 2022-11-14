![PortableIgateInOperation](https://user-images.githubusercontent.com/3480859/186691939-47f6a4de-bb7e-4e23-a54c-88631a07a703.jpg)
Foto Manuel Lausmann, DO3MLA

iGate móvel por Manuel Lausmann DO3MLA
©Manuel Lausmann [YouTube Channel (German)](https://www.youtube.com/c/ManuelLausmann-Funkempfang) [Website](https://www.qsl.net/do3mla/)

# Hardware / Software needed
(iGate Firmware por Peter Buchegger OE5BPA)
(Hardware: [TTGO T-Beam](https://amzn.to/3pvF3z6) V1 or V1,1)

# Why a mobile LoRa APRS iGate?
Um LoRa APRS iGate móvel pode fornecer funcionalidade iGate em qualquer lugar que haja uma ligação Wi-Fi.  Por exemplo, tome o seu iGate na sua próxima subida da colina SOTA, férias, acampamento, etc. com várias paragens. 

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

# É tudo o que há para fazer. 
A primeira execução do TTGO pode demorar até 10min até que o GPS obtenha uma correção. 

**Importante!** Vá lá fora para ter uma boa receção de GPS.  O LED vermelho ao lado do chip UBlox GPS deve estar a piscar.  Quando tudo isto estiver feito, a posição atual do GPS será usada para reportar a localização do iGate para cada transmissão de sinalização enviada para o servidor APRS..

**Importante!** A posição lat-lon pode parecer saltar um pouco enquanto salta ou caminha, bem como durante um impasse.  Veja a figura abaixo:

![image](https://user-images.githubusercontent.com/3480859/186692739-e193a761-81ae-4c6e-9344-a30b3093ab09.png)

Foto Manuel Lausmann, DO3MLA

A localização do iGate móvel não é rastreada tão rapidamente como um localizador, mas é totalmente capaz de atualizar a sua localização usando o GPS.
![image](https://user-images.githubusercontent.com/3480859/188323583-7039a94e-ad22-45cf-a1c6-881490d2d53b.png)