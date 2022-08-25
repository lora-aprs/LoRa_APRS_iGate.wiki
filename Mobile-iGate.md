![PortableIgateInOperation](https://user-images.githubusercontent.com/3480859/186691939-47f6a4de-bb7e-4e23-a54c-88631a07a703.jpg)
Photo Courtesy Manuel Lausmann, DO3MLA

By Manuel Lausmann DO3MLA
©Manuel Lausmann YouTube Channel Website
Mobiles LoRa APRS Igate
(Firmware von Peter Buchegger OE5BPA)
(Hardware: TTGO T-Beam V1 oder V1,1)
Warum ein mobiles Igate: SOTA Igate, Urlaub, Camping usw. mit mehrfachen Standortwechseln.
Installation der Firmware nach Anleitung in Videoformat oder als PDF.
Empfehlung: Vor Beginn der Installation ein GPS RESET am TTGO T-Beam durchführen, um 
Problem von Anfang an zu vermeiden.
Empfehlenswert für ein mobiles Igate ist die Konfiguration mehrere Accesspoints 
(Internetzugänge) wie z. B der WLAN-Hotspot vom Smartphone, mobiler Router usw., damit 
man nicht je nach AP die Config neu editieren und aufs TTGO T-Beam laden muss
## Allow multiple AP's
Mehrere APs einrichten
Siehe in DATA > is-cfg.json und füge wie im Bild mehrere APs in den Code ein. 
WICHTIG! Achte auf jedes Komma und Klammer und sonstige Zeichen und Abstände.

![image](https://user-images.githubusercontent.com/3480859/186692317-188dcb57-329f-45dc-81bf-055af487c457.png)
Photo Courtesy Manuel Lausmann, DO3MLA

## Set the lat-lon source to come from the GPS
DATA > is-cfg.json GPS auf true setzen

![image](https://user-images.githubusercontent.com/3480859/186692529-3382783a-ed47-4fd7-a3b2-d2b95b038d6d.png)
Photo Courtesy Manuel Lausmann, DO3MLA

Das wars schon, mehr ist nicht zu machen. Bei einem erst Start des TTGO kann es bis zu 10min 
dauern bis das GPS FIX hat. Wichtig! Ins freie gehen um GPS Empfang zu bekommen.
Wenn dies alles erledigt ist sollte die aktuelle GPS Position bei jeder Beacon Übertragung mit 
gesendet werden zum APRS Server.
Wichtig!
Die Position kann etwas 
springen bzw. wandern auch 
Im Stillstand.

![image](https://user-images.githubusercontent.com/3480859/186692739-e193a761-81ae-4c6e-9344-a30b3093ab09.png)
Photo Courtesy Manuel Lausmann, DO3MLA