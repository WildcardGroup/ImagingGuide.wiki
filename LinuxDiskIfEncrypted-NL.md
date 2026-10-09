## Linux-schijfversleuteling controleren
Begin met het bekijken van de opslagindeling van het systeem:
```shell
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT
```
Aanwijzingen voor versleuteling:
* De kolom FSTYPE toont crypto_LUKS
* Een partitie kan niet worden gemount en wordt weergegeven als "unknown"
* Er is LUKS-metadata aanwezig

U kunt dit expliciet bevestigen met cryptsetup<sup>[1](#footnote1)</sup>
```shell
sudo cryptsetup luksDump /dev/sdX#
```
Als het commando LUKS-headerinformatie teruggeeft → de schijf is versleuteld.

Als de schijf normale bestandssystemen toont (ext4, xfs, enz.) en geen crypto_LUKS-vermeldingen → ga verder met het imagen van de volledige schijf.

***

<sup><a name="footnote1">1</a></sup>: ```sudo apt install cryptsetup```
