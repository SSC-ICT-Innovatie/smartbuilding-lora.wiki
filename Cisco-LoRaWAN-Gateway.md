# Installatie
Voordat de configuratie gedaan kan worden voor de Gateway moet de Gateway eerst goed geïnstalleerd worden.

## Benodigdheden
* Netwerk Switch met PoE <- [Cisco Catalyst 3560-CX Series Switches](https://www.cisco.com/c/en/us/support/switches/catalyst-3560-cx-series-switches/series.html#~tab-documents)
* 1 of 2 Antennes voor de Cisco LoRaWAN Gateway
* USB to RJ45 Console kabel <- [Cisco Console kabel](https://www.startech.com/nl-nl/kabels/icusbrollovr)

## Fysieke aansluitingen
De Gateway kan op 2 manieren van stroom voorzien worden. De meest handige is Power over Ethernet (PoE).
Dit kan bijvoorbeeld bereikt worden met een [Cisco Catalyst 3560-CX Series Switches](https://www.cisco.com/c/en/us/support/switches/catalyst-3560-cx-series-switches/series.html#~tab-documents).

De bijgeleverde GPS zender moet ook op de correcte plaats op de Gateway geïnstalleerd worden.

Naast de GPS zender heeft de Gateway ook zijn eigen antennes om het LoRa signaal te verzenden en ontvangen. Deze moeten ook geinstalleerd worden op de Gateway op de juiste aansluitingen. Er kunnen twee antennes geïnstalleerd worden voor groter bereik maar voor een PoC is 1 ook mogelijk.

Als laatste is er [Cisco Console kabel](https://www.startech.com/nl-nl/kabels/icusbrollovr) nodig. Deze moet aangesloten zijn op de Gateway zijn console port en een laptop. 
> Deze kabel komt veel voor en ligt nog vaak ergens tussen dus check eerst even of er ergens nog 1 ligt voordat deze aangeschaft wordt

## Configuratie

Om commands te kunnen uitvoeren op de Cisco Gateway moet je het volgende command invoeren:

`enable`

Vervolgens moet je de versie controleren van de Cisco Gateway. Deze moet minimaal 2.1.x zijn of hoger:

`show version`

Is dit niet het geval dan moet de Cisco Gateway eerst geüpdatet worden via de volgende manier:

* Bereid een USB voor met het FAT32 bestandstype
* Zet daarop de nieuwe versie voor de Cisco Gateway vb: >= ixm_mdm_i_k9-2.1.0.2.tar
* Plaats de USB in de Cisco Gateway

Vervolgens moeten we weer commands uitvoeren:

`usb enable`

`cd usb:/`

`dir`
> Check of het juiste bestand hier staat

Hierna kan je de upgrade uitvoeren:

`archive download-sw firmware /normal /save-reload ixm_mdm_i_k9-2.1.0.2.tar.gz`


