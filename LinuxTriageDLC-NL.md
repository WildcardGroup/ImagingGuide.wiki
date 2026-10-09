## De broncode van DLC gebruiken
Wildcard Group stelt de benodigde repository beschikbaar als gecomprimeerd bestand, maar u kunt ook de [broncode](https://github.com/xophidia/DFIR_Linux_Collector) downloaden. Downloaden is een optie als de machine een internetverbinding heeft.

![DLC git clone](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/DLC_git_clone.png)

Als de machine geïsoleerd is, moeten de benodigde bestanden vanaf de externe schijf worden gekopieerd.

![DLC kopiëren en uitpakken](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/DLC_copy_and_unpack.png)

De vereisten voor het maken van de triage-image zijn:
* Root-rechten
* Het DFIR Linux Collector-script, beschikbaar op een extern medium
* Voldoende ruimte op de externe schijf voor de uitvoer

Om het collectiescript uit te voeren, moeten we ervoor zorgen dat het script uitvoerbaar is:
```shell
chmod +x DFIR_linux_collector
```
![DLC uitvoerbaar](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/DLC_executable.png)

Het script is afhankelijk van "make". Als dat niet aanwezig is, moet het worden geïnstalleerd.
```shell
sudo apt-get install make
```
![DLC compileren](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/DLC_compile.png)

Vervolgens moeten we de scripts voorbereiden:
```shell
cd DFIR_Linux_Collector/
sudo ./setup.sh
```
![DLC setup](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/DLC_setup_start.png)

![DLC setup](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/DLC_setup_end.png)
