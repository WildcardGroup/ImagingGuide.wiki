## Run DFIR Linux Collector
We then need to execute the collection script. 
```shell
sudo ./DFIR_Linux_Collector
```
It will ask some parameters: 
* The case number (Wildcard Group prefers their case number – see your email correspondence subject) or your internal tracker. 
* A description: e.g. infected webserver or restored domain controller. 
* The name of the person creating the triage image
* The hostname of the machine

It then will ask you to select what kind of triage image to collect. Depending on the size of the external media and the amount of machines you need to image and collect on the external media go with option 1,2 or 3. Wildcard Group finds 2 in general sufficient when a memory dump was already collected

![DLC information](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/DLC_Information.png)
 
The script will output the collection in the same directory as where it ran 

![DLC files](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/DLC_Files.png)

 
The _.tar.gz_ file is the primary triage archive to upload to Wildcard Group. Copy it to the external media and upload it to Wildcard Group.