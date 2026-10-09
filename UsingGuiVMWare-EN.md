## Creating a snapshot from a VMWare VM using the GUI
1.	Open the VMware vSphere Client and connect to your ESX server.
2.	Select the virtual machine that you want to create a snapshot of.
3.	Go to the "Summary" tab of the selected virtual machine.
4.	Click on "Create Snapshot" under the "Commands" section.
5.	In the "Create Snapshot" window, enter a name and description for the snapshot (e.g. “infected”).
6.	Select whether you want to include the virtual machine's memory state in the snapshot. (Wildcard Group will need this for a memory analysis) 
7.	Select whether you want to quiesce the virtual machine's file system before taking the snapshot. This is recommended for Windows-based virtual machines.
8.	Click "OK" to create the snapshot.
9.	Wait for the snapshot creation process to complete. This may take some time depending on the size of the virtual machine's disk.

Once the snapshot is created, you can use it as a point-in-time backup of the virtual machine. A snapshot of an infected state can prove to be very useful for a later analysis. 

While the basic steps are similar, the process and user interface for creating snapshots may differ between the ESX and VM-Ware workstation platforms. For example, in ESX-based VMs, you may have to go through the vSphere Client to create a snapshot, while in VMware Workstation, you use the Snapshot menu in the application directly. Additionally, some of the advanced features, such as the ability to quiesce the virtual machine's file system, may not be available in VMware Workstation.
