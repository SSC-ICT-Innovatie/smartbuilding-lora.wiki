# Benodigdheden
Om een werkende IoT Backbone te krijgen zijn er verschillende hardware componenten nodig.
Als voorwaarde van deze PoC heeft Innovatie een Backbone opgeleverd die van de sensor tot aan de Backbone communiceert.

***

## Lijst met benodigdheden:
* [Cisco LoRaWAN Gateway](https://www.cisco.com/c/en/us/products/routers/wireless-gateway-lorawan/index.html)
* Server -> Kan al een simpele [Raspberry Pi 4](https://www.raspberrypi.org/products/raspberry-pi-4-model-b/?resellerType=home) zijn <- Minimum requirement
* Op de server staat een [Linux distrubution](https://www.tecmint.com/linux-distro-for-power-users/) met [Docker](https://www.docker.com/) geïnstalleerd.
* [Sensoren](https://github.com/SSC-ICT-Innovatie/smartbuilding-lora/wiki/_new#sensoren) die met het LoRaWAN protocol communiceert

## Sensoren
Er zijn verschillende sensoren die werken met het LoRaWAN protocol.
De volgende sensoren heeft Innovatie getest:

* [Elsys ERS Desk](https://www.elsys.se/en/lora-ers-desk/)
* [LilyGO TTGO LoRa32 868MHz ESP32](https://www.tinytronics.nl/shop/nl/platforms/ttgo/lilygo-ttgo-lora32-868mhz-esp32)

### Volgende stap -> [Cisco LoRaWAN Gateway](https://github.com/SSC-ICT-Innovatie/smartbuilding-lora/wiki/Cisco-LoRaWAN-Gateway)