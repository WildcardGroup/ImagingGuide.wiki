## DFIR Linux Collector uitvoeren
Vervolgens voeren we het collectiescript uit.
```shell
sudo ./DFIR_Linux_Collector
```
Het script vraagt om enkele parameters:
* Het zaaknummer (Wildcard Group geeft de voorkeur aan het eigen zaaknummer; zie het onderwerp van uw e-mailcorrespondentie) of het nummer uit uw interne tracker.
* Een beschrijving: bijv. geïnfecteerde webserver of herstelde domain controller.
* De naam van de persoon die de triage-image maakt
* De hostnaam van de machine

Daarna wordt u gevraagd te kiezen welk soort triage-image u wilt verzamelen. Kies, afhankelijk van de grootte van het externe medium en het aantal machines waarvan u images en collecties op dat medium moet opslaan, optie 1, 2 of 3. Wildcard Group vindt optie 2 over het algemeen voldoende wanneer er al een geheugendump is verzameld.

![DLC-informatie](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/DLC_Information.png)

Het script schrijft de collectie weg in dezelfde map als waar het is uitgevoerd

![DLC-bestanden](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/DLC_Files.png)


Het _.tar.gz_-bestand is het primaire triage-archief dat naar Wildcard Group moet worden geüpload. Kopieer het naar het externe medium en upload het naar Wildcard Group.
