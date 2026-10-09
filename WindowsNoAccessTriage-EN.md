## Collecting a triage with KAPE from a removed Windows Disk
Creating triage image of a non-accessible system is also possible using the engineering station and the proper drive adapters. After connecting the drive to the engineering station make sure you can see the volume on the drive and note its drive letter from where it has been mounted. 

Either then adapt the _kape.cli file or lauch using a manual command while changing the: 

```shell
--tsource MOUNTED_DRIVE_LETTER:
```

To reflect the correct drive letter where the disk is mounted in, the rest of the command line can be run as stated in section [5.1.c. Triage](WindowsTriage-EN). 