## Capturing Linux Disks
Disk acquisition on Linux should be performed as quickly and simply as possible. For Wildcard Group purposes, the workflow is reduced to four essential steps:
* [Check if the disk is encrypted](LinuxDiskIfEncrypted-EN)
* If the disk is NOT encrypted → [acquire a raw disk image with dd](LinuxDiskdd-EN)
* If the disk IS encrypted → [image only the decrypted (mounted) partition](LinuxDiskDecryptedPartition-EN)
* Zip and upload