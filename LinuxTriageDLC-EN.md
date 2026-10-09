## Using the source code of DLC
Wildcard Group will provide you with the needed repository as a compressed file though you can also download it the [source code](https://github.com/xophidia/DFIR_Linux_Collector). Downloading is an option if the machine has internet connection.

![DLC git clone](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/DLC_git_clone.png)

If the machine is isolated the files needed need to be copied from the external drive. 

![DLC copy and unpack](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/DLC_copy_and_unpack.png)

The requirements for doing the triage image are the following: 
* Root privileges
* The DFIR Linux Collector script available on external media
* Sufficient space on the external drive for output

To run the collection script we need to ensure the script is executable:
```shell
chmod +x DFIR_linux_collector
```
![DLC executable](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/DLC_executable.png)
 
The script does have a dependency for “make”. So if you do not have that it needs to be added. 
```shell
sudo apt-get install make
```
![DLC compile](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/DLC_compile.png)

Next we need to prepare the scripts: 
```shell
cd DFIR_Linux_Collector/
sudo ./setup.sh
```
![DLC setup](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/DLC_setup_start.png)

![DLC setup](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/DLC_setup_end.png)