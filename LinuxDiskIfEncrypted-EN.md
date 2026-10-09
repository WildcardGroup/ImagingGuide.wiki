## Check for Linux Disk Encryption
Begin by inspecting the system’s storage layout:
```shell
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT
```
Indicators of encryption:
* The FSTYPE column shows crypto_LUKS
* A partition cannot be mounted and appears as "unknown"
* LUKS metadata is present
 
You may confirm explicitly using cryptsetup<sup>[1](#footnote1)</sup>
```shell
sudo cryptsetup luksDump /dev/sdX#
```
If the command returns LUKS header information → the disk is encrypted.

If the disk shows normal filesystems (ext4, xfs, etc.) and no crypto_LUKS entries → proceed with full disk imaging.

***

<sup><a name="footnote1">1</a></sup>: ```sudo apt install cryptsetup```