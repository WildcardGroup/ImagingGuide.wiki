## Limited or no access to a Linux system
If no access to the Linux system is possible—because the machine will not boot, credentials are unavailable, or the host is otherwise inaccessible—the acquisition workflow is effectively the same as the workflow described in Section [5.ii. No Access](WindowsNoAccess-EN)

The same core steps apply:
* Remove the disk from the target system.
* Connect it to the engineering workstation using the appropriate adapters (SATA, NVMe, SAS, etc.).
* Perform a full disk image of the device using the tools and procedures described in Section [5.ii. No Access](WindowsNoAccess-EN) ([FTK Imager](WindowsDisk-EN) or an equivalent Linux acquisition tool, such as [dd](LinuxDiskdd-EN)).

Perform offline file-based triage if needed.
Linux disks can be imaged on either a Windows-based engineering workstation (using [FTK Imager](WindowsDisk-EN)) or a Linux workstation (using [dd](LinuxDiskdd-EN)). The workflow is unchanged.