## Linux-geheugen vastleggen met AVML
AVML is een enkele statische binary, verspreid door Microsoft, die geheugen kan vastleggen van de meeste moderne Linux-kernels zonder dat compilatie, kernelmodules of herconfiguratie van het systeem nodig zijn. Het is eenvoudig, betrouwbaar en geschikt voor IR-scenario's waarin snelheid essentieel is.

Vereisten:
* Root-toegang (sudo of een directe root-shell)
* De [avml-binary](https://github.com/microsoft/avml/releases/latest/download/avml) op de externe IR-schijf
* Voldoende vrije ruimte op de externe schijf om de geheugendump op te slaan

Wildcard Group stelt de benodigde binary op verzoek beschikbaar; u kunt deze ook rechtstreeks downloaden uit de openbare GitHub-repository van Microsoft. De voorgecompileerde binaries worden aanbevolen. Wilt u de broncode controleren voordat u deze uitvoert, dan staat het u uiteraard vrij om dat te doen.
#### Procedure:
* Kopieer de AVML-binary lokaal naar een map op het doelsysteem
```shell
cp /media/USER/EXTERNALMEDIA_NAME/avml ./LOCAL_FOLDER
```
* Maak het bestand uitvoerbaar
```shell
sudo chmod +x ./LOCAL_FOLDER/avml
```
* Voer AVML rechtstreeks uit vanaf het lokale systeem en sla de uitvoer op op de externe schijf<sup>[1](#footnote1)</sup>
```shell
sudo ./avml /mnt/external/linux_memory.lime
```
* Wacht tot de tool de acquisitie heeft voltooid. Er wordt een volledige RAM-image in LiME-compatibel formaat naar de externe schijf geschreven.

![AVML RAM-image](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/AVML_RAM_Image.png)

* Upload de resulterende geheugendump naar Wildcard Group, samen met het overige verzamelde bewijsmateriaal.

![Door AVML verzamelde bestanden](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/AVML_Collected_Files.png)

<sup><a name="footnote1">1</a></sup>: /mnt/external geeft aan waar u de externe schijf hebt gemount. Dit kan ook /media/user/medianame zijn
