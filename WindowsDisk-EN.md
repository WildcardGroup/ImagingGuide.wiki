## Capturing Windows Disks with FTK Imager
1.	Open FTK Imager (as administrator) and click on the "Create Disk Image" option in the main menu (File).

![FTK Imager select source](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/FTKImager_Select_Source.png)

2.	Select either physical drive or logical drive depending on the presence of full disk encryption. When the latter is present a logical drive will image the unencrypted version of the volume in stead of the encrypted part and will make communicating the encryption method and recovery keys unneeded. 
3.	Select the physical drive (or logical volume) you want to image. Wildcard Group will always want a copy of the volume/drive containing the operating system of the system. 

![FTK Imager select drive](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/FTKImager_Select_Drive.png)
 
4.	Press finish (its not the end of the process, it is just the finish of the source selection)
5.	Now we will specify where the image will be written to.

![FTK Imager create image](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/FTKImager_Create_Image.png)
 
6.	Keep the selection as shown above and click the “add” button a bit left from the center of the screen. 
7.	Select the E01 option as this is the most common format for digital forensics and allows for the creation of a compressed image. 

![FTK Imager image type](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/FTKImager_Image_Type.png)
 
8.	Press next and fill in the case information (will be added to the image file) 

![FTK Imager evidence information](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/FTKImager_Evidence_Information.png)

- Fill out the fields:
  -	Case Number: The Wildcard Group case number
  -	Evidence number: Possibly for your own reference number of blanc
  -	Unique Description: Please state the HOSTNAME of the computer
  -	Examiner: Your Name or initials
  -	Notes: All additional information you want to give to Wildcard Group: e.g. **OS Volume – Infected Domain Controller DC1** or **Restored Image SCCM Server Physical disk 2**


9.	Click Next
10.	Specify the location for the image and its filename (excluding the extension). 

![FTK Imager image destination](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/FTKImager_Image_Destination.png)

11.	In order to avoid the disk image being split in plenty of small separate files either specify a large number in the Image Fragment Size box (e.g. 50.000) or set it to 0 to avoid segmentation all together. 
12.	Set compression to 9 to create the smallest possible image (will speed up data transfer and upload time) 

![FTK Imager image destination tweaks](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/FTKImager_Image_Destination_Tweaks.png)
 
13.	Press Finish
14.	Press Start

![FTK Imager start create image](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/FTKImager_Create_Image_Start.png)
 
15.	Wait for the process to complete. 
16.	After completing it will Verify the images to see if the original source and the image are the same. If pressed for time this process can be skipped by aborting the verification step or not selecting the “Verify Images after they are created” box. 
17.	Collect your image files in the specified folder.

