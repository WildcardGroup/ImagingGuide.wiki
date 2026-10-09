## Preparing Mass storage
When creating disk images, the amount of disk space required varies depending on the host and methods used. Even though triage-collection and compression can reduce the necessary volume, it is still safe to say that there will be a significant need for mass storage devices.

To prepare for this, Wildcard Group recommends having at least a 2 TB (or more) external SSD with a USB 3 (or faster) interface available for the offline collection of triage- and memory images. For the collection of full disk images and larger memory dumps, a series of larger external HDDs could be used. The disk should be formatted in a file system that is readable for the target machines. Wildcard Group recommends NTFS for Windows systems and Ext4 for Linux systems.

Additionally, having a dedicated network attached storage device for IR purposes that is offline and standby until an incident is declared can be a useful tool, depending on the situation.

An example of a prepared external drive, prepared with software<sup>[1](#footnote1)</sup> and a dedicated image folder is shown below.

![prepared external drive](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/Prepared_Drive.png)

***

<a name="footnote1">1</a>: For Windows based systems