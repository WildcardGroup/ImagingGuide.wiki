## Capture of Linux Memory with AVML
AVML is a single static binary distributed by Microsoft that can acquire memory from most modern Linux kernels without requiring compilation, kernel modules, or system reconfiguration. It is simple, reliable, and suitable for IR scenarios where speed is essential.

Requirements:
* Root access (sudo or direct root shell)
* The [avml binary](https://github.com/microsoft/avml/releases/latest/download/avml) placed on the external IR drive
* Sufficient free space on the external drive to store the memory dump

Wildcard Group will provide you with the required binary upon request, alternatively you can download it directly from Microsoft’s public GitHub repository. The precompiled binaries are recommended, if you want to check the source code before running it you are welcome to do so. 
#### Procedure: 
* Copy the AVML binary locally to a folder on the target system
```shell
cp /media/USER/EXTERNALMEDIA_NAME/avml ./LOCAL_FOLDER
```
* Make the file executable
```shell
sudo chmod +x ./LOCAL_FOLDER/avml
```
* Run AVML directly from the local system and save toward the external drive<sup>[1](#footnote1)</sup>
```shell
sudo ./avml /mnt/external/linux_memory.lime
```
* Wait for the tool to complete the acquisition. A full RAM image will be written to the external drive in LiME-compatible format.

![AVML RAM image](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/AVML_RAM_Image.png)

* Upload the resulting memory dump to Wildcard Group together with any other collected evidence.

![AVML collected files](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/AVML_Collected_Files.png)

<sup><a name="footnote1">1</a></sup>: /mnt/external is an indication of where you mounted the external drive. It can also be /media/user/medianame