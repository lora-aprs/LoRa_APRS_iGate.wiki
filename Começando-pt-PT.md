## Indicativo (Callsign)

Defina o campo 'Callsign' para o seu indicativo (Callsign) oficial.



*exemplo:*
```
"callsign": "CT1ABC-10",
```

## Wifi

Defina um, mais ou nenhum ponto de acesso Wifi com a matriz `wifi`.
Se você não quiser usar nenhum ponto de acesso Wi-Fi, basta excluir a matriz wifi.

### um Ponto de Acesso (AP)

*exemplo:*
```
"wifi": {
	"AP": [
		{
			"SSID": "NOME-DA-TUA-REDE-WIFI",
			"password": "PASSWORDWIFI"
		}
	]
},
```

### vários pontos de acesso (APs)

*exemplo:*
```
"wifi": {
	"AP": [
		{
			"SSID": "NOME-DA-TUA-REDE-WIFI",
			"password": "PASSWORDWIFI"
		},
		{
			"SSID": "NOME-DA-TUA-REDE-WIFI",
			"password": "PASSWORDWIFI"
		}
	]
},
```

## coisas gerais de rede

Você pode usar a secção `network` para definir um IP estático com configurações de sub-rede, gateway e DNS.
O padrão é usar o IP de um servidor DHCP por meio do campo `DHCP` definido como verdadeiro ("DHCP": true,),para usar IP estático coloca o DHCP como falso ("DHCP": false,).

*exemplo:*
```
"network": {
	"DHCP": true,
	"staticIP": "192.0.2.100",
	"subnet": "255.255.255.0",
	"gateway": "192.0.2.1",
	"dns1": "192.0.2.1",
	"dns2": "1.1.1.1"
},
```

## Configurações de beacon 

O campo `message` na secção `beacon` é para definir a mensagem que deve ser sinalizada via APRS-IS e/ou HF. **Lembre-se:** em HF é melhor usar mensagens bem curtas!

O campo `position` deve ser definido para a sua posição da sua board, que deve ser exibida para outros usuários ou aprs.fi etc.

O campo `timeout` é usado para definir quando a próxima mensagem deve ser sinalizada no APRS-IS e/ou HF. O tempo limite é em minutos.

*exemplo:*
```
"beacon": {
	"message": "LoRa iGATE & Digi, Info: github.com/lora-aprs/LoRa_APRS_iGate",
	"position": {
		"latitude": 0.000000,
		"longitude": 0.000000
	},
	"timeout": 15
},
```

## APRS-IS

A seção `aprs_is` é usada para definir as configurações do APRS-IS. Se a conexão APRS-IS for construída, a mensagem beacon é sempre publicada na seção `beacon`.

Você pode ativar ou desativar (somente no caso do Digipeater) a conexão APRS-IS com o campo `ativo`.

Você precisa definir sua `senha` se quiser ter uma conexão APRS-IS. Você pode gerar a senha com esta página da web: https://apps.magicbug.co.uk/passcode/

Com o campo `server` você pode alternar entre diferentes servidores.
Alguns exemplos de servidores:
- euro.aprs2.net (escolherá sempre um servidor diferente na europa.)
- ...

Com o campo `port` você pode definir a porta no servidor APRS-IS. O padrão é 14580 e é usado em 99% de todos os servidores.

*exemplo:*
```
"aprs_is": {
	"active": true,
	"passcode": "",
	"server": "euro.aprs2.net",
	"port": 14580
},
```

## Digipeater

Na seção `digi` é usado para configurar um digipeater.

**Você precisa seguir as restrições do seu país! NÃO ative o digipeater quando você não tem permissão para executar uma estação de trabalho automático!**

Para ativar o digipeater defina o campo `active` como `true`.

Se você deseja enviar sua posição de beacon com mensagem, defina o campo `beacon` como verdadeiro (true).

*exemplo:*
```
"digi": {
	"active": false,
	"beacon": false
},
```

## LoRa

Na seção `lora` você pode alterar vários parâmetros para o modem LoRa. Basta alterar essas configurações ,caso você sabe o que está a fazer.

*exemplo:*
```
"lora": {
	"frequency_rx": 433775000,
	"frequency_tx": 433775000,
	"power": 20,
	"spreading_factor": 12,
	"signal_bandwidth": 125000,
	"coding_rate4": 5
},
```

## Display

A seção `display` é usada para controlar o comportamento do display OLED.

Se você deseja que seu OLED esteja sempre ligado, você precisa definir o campo `always_on` como `true`. Isso deve ser usado para verificar alguns problemas ou verificar se tudo está funcionando.
Em operação normal, essa configuração deve ser alterada para 'falso', pois o OLED queimará muito rapidamente.

Se você tiver `always_on` definido como `false`, o campo `timeout` será usado para desligar o display após um certo tempo (segundos).

Você pode usar o campo `overwrite_pin` se você conectou um switch externo a um ESP GPIO. Com este botão, você pode ativar o OLED novamente se estiver desligado (atualmente não está funcionando porque faltam algumas partes do código).

Se o seu display estiver de cabeça para baixo, tente mudar o campo `turn180` para `false`.

*exemplo:*
```
"display": {
	"always_on": true,
	"timeout": 10,
	"overwrite_pin": 0,
	"turn180": true
},
```

## Servidor FTP 

O iGate possui um servidor FTP embutido que você pode usar para atualizar a configuração.

Use o campo `ativo` para ativar o servidor FTP.

A matriz `user` pode ser usada para definir um ou mais usuários que podem acessar o servidor FTP.

*exemplo com um utilizador:(user)*
```
"ftp": {
	"active": false,
	"user": [
		{
			"name": "ftp",
			"password": "ftp"
		}
	]
},
```

*exemplo com dois utilizadores:*
```
"ftp": {
	"active": false,
	"user": [
		{
			"name": "ftp",
			"password": "ftp"
		},
		{
			"name": "other_user",
			"password": "other_pass"
		}
	]
},
```

## Servidor NTP 

Com o campo `ntp_server` é possível configurar um servidor ntp para buscar a hora atual.

*exemplo:*
```
"ntp_server": "pool.ntp.org"
```
