## Compress the acquired files and upload
As the dd images are uncompressed copies and contain large parts of empty disk space they will compress rather well in general. Reducing the size will make sure no time is wasted during the upload process. 
```shell
cd /mnt/external/
zip disk_images.zip *.dd
```
alternatively using tar/gzip the commands are: 
```shell
cd /mnt/external/
tar -czf disk_images.tar.gz *.dd
```
Doing this each time you have created a disk image saves space on your external medium. The commands are, however, geared towards doing it once you have created the initial disk images.

### Uploading
Please refer to below pages for uploading instructions
* [Upload instructions](Upload-EN)