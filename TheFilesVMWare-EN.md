## VMWare Files
A VMware-based virtual machine is also made up of several files that are stored on a datastore, which is a storage location accessible to the ESXi host or vCenter Server. These files work together to create and run the virtual machine:
1.	Virtual Machine Configuration File (.vmx): This file contains the configuration settings for the virtual machine, such as the virtual hardware configuration, guest operating system type, and virtual machine name.
2.	Virtual Disk File (.vmdk): This file contains the virtual hard drive of the virtual machine. It stores the operating system, applications, and user data that are installed on the virtual machine. The virtual disk file can be stored in different formats, such as thin provisioned or thick provisioned.
3.	Snapshot File (.vmsd, .vmsn): A snapshot is a point-in-time copy of the virtual machine's state. When a snapshot is taken, a snapshot file is created to store the changes made to the virtual machine since the snapshot was taken. The .vmsd file stores information about snapshots, while the .vmsn file stores the state of the virtual machine at the time the snapshot was taken.
4.	Redo Log File (.vmdk or .vswp): This file is created when a virtual machine is running from a snapshot. It is used to store changes made to the virtual machine's disks that are not written directly to the original disk file.
5.	Log File (.log): This file contains information about the virtual machine's operations, including events, errors, and warnings.

![VMWare Files](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/VMWare_Files.png)


All of these files work together to create and run the virtual machine. The virtual machine configuration file contains the configuration settings for the virtual hardware and operating system, while the virtual disk file stores the operating system, applications, and user data. Snapshots allow you to capture a point-in-time copy of the virtual machine's state, while the redo log file stores changes made to the virtual machine's disks when running from a snapshot. Finally, the log file contains information about the virtual machine's operations.
