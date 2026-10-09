## Alleen de ontsleutelde (gemounte) Linux-partitie vastleggen
Het vastleggen van het fysieke versleutelde apparaat is voor Wildcard Group niet nuttig, omdat het alleen versleutelde data bevat. In plaats daarvan moet alleen het ontgrendelde/ontsleutelde volume worden geïmaged.

De eerste stap is het ontgrendelen van de versleutelde partitie (alleen mogelijk als de passphrase of het keyfile beschikbaar is.)
```shell
sudo cryptsetup luksOpen /dev/sdX# luks_drive
```
Dit maakt een ontsleutelde mapping aan onder: _/dev/mapper/luks_drive_

Nu maken we een image van het ontsleutelde volume:
```shell
sudo dd if=/dev/mapper/luks_drive of=/mnt/external/decrypted_volume.dd bs=4M status=progress
```
