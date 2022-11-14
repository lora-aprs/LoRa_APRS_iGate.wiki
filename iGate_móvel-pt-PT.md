![PortableIgateInOperation](https://user-images.githubusercontent.com/3480859/186691939-47f6a4de-bb7e-4e23-a54c-88631a07a703.jpg)
Foto adquirida por cortesia de Manuel Lausmann, DO3MLA

iGate móvel por Manuel Lausmann DO3MLA
©Manuel Lausmann [YouTube Channel (German)](https://www.youtube.com/c/ManuelLausmann-Funkempfang) [Website](https://www.qsl.net/do3mla/)

# Hardware / Software necessário 
(iGate Firmware por Peter Buchegger OE5BPA)
(Hardware: [TTGO T-Beam](https://amzn.to/3pvF3z6) V1 or V1,1)

# Why a mobile LoRa APRS iGate?
Um LoRa APRS iGate móvel pode fornecer funcionalidade iGate em qualquer lugar que haja uma ligação Wi-Fi.  Por exemplo, tome o seu iGate na sua próxima subida da colina SOTA, férias, acampamento, etc. com várias paragens. 

# Configuração
Instala o [firmware](https://github.com/lora-aprs/LoRa_APRS_iGate) Igate no TTGO T-Beam, siga as intruções neste [video](https://www.youtube.com/watch?v=-KdFQEaNC1k&t=670s) ou por [PDF](http://mala-one.de/Lora-APRS/).  Então, antes de flashar, faça as alterações recomendadas abaixo.
Recomendação: Antes de iniciar a instalação, execute um [GPS Reset](https://github.com/lora-aprs/TTGO-T-Beam_GPS-reset) no TTGO T-Beam para evitar problemas.

## Permitir vários Pontos de Acesso (APs)
Recomenda-se que um LoRa APRS iGate móvel seja configurado com vários pontos de acesso Wi-Fi, como por exemplo ponto de acesso Wi-Fi do smartphone, roteador móvel, roteador de casa, etc., para evitar a edição repetida da configuração por causa dos pontos de acesso, você pode pré-carregar até três combinações de SSID e senha no TTGO T-Beam.

Editar DADOS (DATA) > is-cfg.json e insira as combinações de SSID e senha para vários APs no código conforme mostrado na figura abaixo:
 
**Importante!** Ao editar o arquivo JSON, preste atenção a cada vírgula, parênteses e outros caracteres, bem como ao espaçamento.

![image](https://user-images.githubusercontent.com/3480859/186692317-188dcb57-329f-45dc-81bf-055af487c457.png)
Foto adquirida por cortesia de Manuel Lausmann, DO3MLA

## Defina a fonte lat-lon para vir do GPS
Editar DADOS (DATA) > is-cfg.json e defina "use_gps" como verdadeiro (true). Veja a figura abaixo:


![image](https://user-images.githubusercontent.com/3480859/186692529-3382783a-ed47-4fd7-a3b2-d2b95b038d6d.png)
Foto adquirida por cortesia de Manuel Lausmann, DO3MLA

# É tudo o que há para fazer. 
A primeira execução do TTGO pode demorar até 10min até que o GPS obtenha uma correção. 

**Importante!** Vá lá fora para ter uma boa receção de GPS.  O LED vermelho ao lado do chip UBlox GPS deve estar a piscar.  Quando tudo isto estiver feito, a posição atual do GPS será usada para reportar a localização do iGate para cada transmissão de sinalização enviada para o servidor APRS..

**Importante!** A posição lat-lon pode parecer saltar um pouco enquanto salta ou caminha, bem como durante um impasse.  Veja a figura abaixo:

![image](https://user-images.githubusercontent.com/3480859/186692739-e193a761-81ae-4c6e-9344-a30b3093ab09.png)

Foto adquirida por cortesia de Manuel Lausmann, DO3MLA

A localização do iGate móvel não é rastreada tão rapidamente como um localizador, mas é totalmente capaz de atualizar a sua localização usando o GPS.
![image](https://user-images.githubusercontent.com/3480859/188323583-7039a94e-ad22-45cf-a1c6-881490d2d53b.png)