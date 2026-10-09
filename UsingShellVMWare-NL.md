## Een snapshot maken van een VMWare-VM via de command line
De command line voor ESX-hosts en VMware Workstation verschilt enigszins. Voor ESX maakt het volgende commando een snapshot inclusief het geheugen:
```shell
vim-cmd vmsvc snapshot.create vmid snapshot_name snapshot_description snapshot_memory snapshot_quiesce
```
Voor VMware Workstation gebruikt u de volgende regel:
```shell
vmrun snapshot /path/to/vmxfile snapshot_name -memory -quiesce
```

Hieronder lichten we de parameters in deze twee commando's toe.

* **/path/to/vmxfile** is het pad naar het configuratiebestand van de virtuele machine
* **snapshot_name** is de naam van de snapshot die wordt gemaakt.
* **vmid** is de ID van de virtuele machine.
* **snapshot_name** is de naam van de snapshot die wordt gemaakt.
* **snapshot_description** is een optionele beschrijving van de snapshot.
* **snapshot_memory** is een booleaanse waarde (0 of 1) die aangeeft of de geheugentoestand van de virtuele machine in de snapshot wordt opgenomen
* **snapshot_quiesce** is een booleaanse waarde (0 of 1) die aangeeft of het bestandssysteem van de virtuele machine wordt gequiesced voordat de snapshot wordt gemaakt.
