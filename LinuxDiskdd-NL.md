## Een volledige raw Linux-schijf vastleggen met dd
Voor niet-versleutelde schijven geeft Wildcard Group de voorkeur aan acquisitie van de volledige fysieke schijf. Hiermee worden alle partities, de vrije ruimte en restanten van verwijderde bestanden vastgelegd.

$${\\color{red}BELANGRIJK}$$

**VERWISSEL IF (INPUT FILE) EN OF (OUTPUT FILE) NIET, ANDERS WIST U DE DOELSCHIJF.**

**HET KAN VERSTANDIG ZIJN OM UW COMMANDO DOOR EEN ANDERE PERSOON TE LATEN CONTROLEREN VOORDAT U OP ENTER DRUKT**

Gebruik:
```shell
sudo dd if=/dev/sdX of=/mnt/external/disk_image.dd bs=4M status=progress
```
Hierbij is **sdX** de fysieke schijf die u wilt imagen, en volgt na of= het uitvoerbestand op de locatie waar u het naartoe wilt schrijven.
Een blokgrootte van 4M levert goede prestaties, maar is een optionele parameter.

![dd-uitvoer](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/dd.png)


$${\\color{red}BELANGRIJK}$$

**VERWISSEL IF (INPUT FILE) EN OF (OUTPUT FILE) NIET, ANDERS WIST U DE DOELSCHIJF.**

**HET KAN VERSTANDIG ZIJN OM UW COMMANDO DOOR EEN ANDERE PERSOON TE LATEN CONTROLEREN VOORDAT U OP ENTER DRUKT**
