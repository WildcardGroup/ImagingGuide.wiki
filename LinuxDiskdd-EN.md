## Acquire a full raw Linux disk with dd
For unencrypted disks, Wildcard Group prefers full physical disk acquisition. This captures all partitions, free space, and deleted file remnants.

$${\\color{red}IMPORTANT}$$

**DO NOT SWAP IF (INPUT FILE) AND OF (OUTPUT FILE) OR YOU WILL WIPE THE TARGET DISK.**

**IT MIGHT BE ADVISABLE TO HAVE ANOTHER PERSON VALIDATE YOUR COMMAND BEFORE PRESSING ENTER**

Use:
```shell
sudo dd if=/dev/sdX of=/mnt/external/disk_image.dd bs=4M status=progress
```
With **sdX** the physical disk you want to image and after of= the output file in the location you want to write it too.
A block size of 4M provides good performance but is an optional parameter.

![dd output](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/dd.png)


$${\\color{red}IMPORTANT}$$

**DO NOT SWAP IF (INPUT FILE) AND OF (OUTPUT FILE) OR YOU WILL WIPE THE TARGET DISK.**

**IT MIGHT BE ADVISABLE TO HAVE ANOTHER PERSON VALIDATE YOUR COMMAND BEFORE PRESSING ENTER**