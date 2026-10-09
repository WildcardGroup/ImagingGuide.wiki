## Acquiring only the decrypted (mounted) Linux partition
Capturing the physical encrypted device is not useful for Wildcard Group, because it contains only encrypted data. Instead, only the unlocked/decrypted volume should be imaged.

The first step is to unlock the encrypted partition (Only possible when the passphrase or keyfile is available.)
```shell
sudo cryptsetup luksOpen /dev/sdX# luks_drive
```
This creates a decrypted mapping under: _/dev/mapper/luks_drive_

Now we need to acquire an image of the decrypted volume: 
```shell
sudo dd if=/dev/mapper/luks_drive of=/mnt/external/decrypted_volume.dd bs=4M status=progress
```