## Hyper-V files to upload for investigation
For an investigation on a powered down machine, it is sufficient to have a copy of the VHD(X) file. Specifically, the VHD(X) file containing the operating system would have the most valuable evidence for a Wildcard Group investigation.

If Wildcard Group needs to assess the volatile memory of a virtual machine, a snapshot must be created. The contents of the volatile memory of a virtual machine are saved in the "virtual machine saved state" file (a .bin file) when a snapshot or save state is taken. This file is in the virtual machine's configuration folder, along with the virtual hard disk and other configuration files. 

To work with snapshots of a machine, which provide point-in-time variations of the same machine, all the files described above need to be uploaded, except the snapshot files from a different and non-active fork of snapshots.

### Uploading
Please refer to below pages for uploading instructions
* [Upload instructions](Upload-EN)