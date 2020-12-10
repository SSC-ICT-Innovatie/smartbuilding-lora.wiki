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
