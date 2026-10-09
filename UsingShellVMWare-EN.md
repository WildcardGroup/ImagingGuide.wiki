## Creating a snapshot from a VMWare VM using the shell command line
The command line for ESX hosts and VM-ware workstation is slightly different. For ESX the following will create a snapshot including its memory: 
```shell
vim-cmd vmsvc snapshot.create vmid snapshot_name snapshot_description snapshot_memory snapshot_quiesce
```
While for VM-ware workstation the following line needs to be used: 
```shell
vmrun snapshot /path/to/vmxfile snapshot_name -memory -quiesce
```

Allow us to explain the parameters in these two command lines.

* **/path/to/vmxfile** is the path to the virtual machine configuration file 
* **snapshot_name** is the name of the snapshot to be created.
* **vmid** is the ID of the virtual machine.
* **snapshot_name** is the name of the snapshot to be created.
* **snapshot_description** is an optional description of the snapshot.
* **snapshot_memory** is a boolean value (0 or 1) indicating whether to include the virtual machine's memory state in the snapshot
* **snapshot_quiesce** is a boolean value (0 or 1) indicating whether to quiesce the virtual machine's file system before taking the snapshot.
