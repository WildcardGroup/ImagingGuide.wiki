## Hyper-V-bestanden om te uploaden voor onderzoek
Voor onderzoek van een uitgeschakelde machine volstaat een kopie van het VHD(X)-bestand. Met name het VHD(X)-bestand dat het besturingssysteem bevat, levert het meest waardevolle bewijsmateriaal op voor een onderzoek door Wildcard Group.

Als Wildcard Group het vluchtige geheugen van een virtuele machine moet beoordelen, moet er een snapshot worden gemaakt. De inhoud van het vluchtige geheugen van een virtuele machine wordt opgeslagen in het bestand "virtual machine saved state" (een .bin-bestand) wanneer een snapshot of save state wordt gemaakt. Dit bestand staat in de configuratiemap van de virtuele machine, samen met de virtuele harde schijf en andere configuratiebestanden.

Om met snapshots van een machine te werken, die momentopnamen van dezelfde machine op verschillende tijdstippen vormen, moeten alle hierboven beschreven bestanden worden geüpload, met uitzondering van de snapshot-bestanden uit een andere, niet-actieve tak van snapshots.

### Uploaden
Raadpleeg de onderstaande pagina's voor instructies over het uploaden
* [Uploadinstructies](Upload-NL)
