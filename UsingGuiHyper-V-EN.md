## Creating a snapshot from Hyper-V using the GUI
1.	Open Hyper-V Manager by searching for it in the Windows Start Menu or by using the Run command (press the Windows key + R and type virtmgmt.msc).
2.	Select the virtual machine for which you want to create a snapshot in the left pane.
3.	Click on the "Snapshot" option in the right pane.
4.	Click on "Create Snapshot" from the drop-down menu.
5.	In the "Name" field, give the snapshot a descriptive name that indicates what the snapshot represents (e.g. “infected”).
6.	Enter a description (e.g. “infected”) of the snapshot in the "Description" field.
7.	If prompted, pick a Production Checkpoint. 
8.	Click "Create" to create the snapshot. This may take a few minutes, depending on the size of the virtual machine.

Once the snapshot is created, it will appear in the "Snapshots" pane. You can now use this snapshot to restore the virtual machine to this point-in-time if necessary.