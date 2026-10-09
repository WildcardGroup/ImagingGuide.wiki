## Access to a physical Windows machine
If during incident response there is still a possibility to access a physical Windows based target machine for evidence collection that opens a good way to do a collection of memory-, full disk and triage images. The needed condition for being able to execute the techniques in this section are the following: 
1.	Access to the machine is possible, by a physical keyboard and screen or by a functioning remote desktop application. 
2.	A local- or domain-administrator credential pair that allows to run software and scripts on the target machine with elevated credentials. 
3.	External mass storage device (either an external drive or external mounted volume)  prepared with the needed software’s and scripts.
    1.	[FTK Imager](FTKImager-EN) 	(Full disk and Memory Images)
    2.	[DumpIt](Dumpit-EN) (Alternative software for memory images)
    3.	[Kape](KAPE-EN) 		(Triage Images) 


### Relevant sections:
* [Memory](WindowsMemory-EN)
* [Disk](WindowsDisk-EN)
* [Triage](WindowsTriage-EN)