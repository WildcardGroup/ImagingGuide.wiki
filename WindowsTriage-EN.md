## Collecting a triage from a Windows system with KAPE

### Procedural steps
1. Download the tool for a [regular device](https://github.com/WildcardGroup/KAPE/raw/refs/heads/main/KAPE%20WildcardGroup%20-%20Standard.zip)  
Download the tool for a [server and an extensive collection](https://github.com/WildcardGroup/KAPE/raw/refs/heads/main/KAPE%20WildcardGroup%20-%20Server%20L.zip)  
Download the tool for a [server and a minimal collection](https://github.com/WildcardGroup/KAPE/raw/refs/heads/main/KAPE%20WildcardGroup%20-%20Server%20XS.zip)

2. Drop the ZIP file onto the machine and decompress the ZIP
3. Open _PowerShell_ as a user with elevated privileges (Administrator), execute kape.exe for offline collection.  
These instructions are also in the ZIP file you just downloaded.
    1. ⚠️Note: you may be provided with a custom __kape.cli_ file and/or the commandline to execute if you still have internet access from the machine so the results are uploaded automatically.
4. The resulting ZIP file is named after the hostname and is stored in a subfolder of C:\WildcardGroup named after the collection date (day and month, e.g. 0910 for 9 October)
5. [Upload](Upload-EN) the directories in C:\WildcardGroup if not done automatically

***

Triage images can be used to quickly assess the severity of the incident and prioritize the response effort. The process of creating a triage image typically involves using specialized tools to collect a subset of artefacts containing the highest yielding results per volume. For a Windows based host Wildcard Group selected the KAPE tool as it is highly customizable in collection target. On top of the targeted collection, it allows to run a set of tools on the machines bringing some decentralized processing power to the table. Kape can be run manually on each target host or deployed with a script from a central location depending on what software deployment tools are available during an incident. 

![KAPE folder contents](https://raw.githubusercontent.com/WildcardGroup/ImagingGuide/refs/heads/main/Resources/Images/KAPE_Folder_Contents.png)
 
A typical Kape folder will look like the picture above and will contain: 
- A Module folder containing custom tools to run decentralized scans. 
- A Target folder containing the artefact collection settings.
- A “_kape.cli” file. This is an optional file containing a command line argument set that will be read when the kape.exe file is executed. After a first execution it will be renamed as it will not be used twice. 
- The actual executable to start the triage collection. 

The file will then run with the prepared arguments set in the .cli file. Alternatively, one can launch the kape.exe file from an elevated PowerShell terminal (PowerShell or command line)<sup>[1](#footnote1)</sup>. Alternatively, one can run the triage collection by right-clicking the kape.exe file and running it as administrator<sup>[1](#footnote1)</sup>. If the .cli file is not available, the arguments can be added inline in the chosen elevated shell. 

Let’s take a look at some of the possible command lines.

The first is the command line that is used for a WildcardGroup_L triage. It is a passive collection script that will collect the artefacts specified in WildcardGroup_L and upload them to a specific Amazon S3 bucket as a zip file named after the hostname, and requires an active internet connection from that machine.
```shell
--tsource C: --tdest C:\WildcardGroup\%d%m --tflush --target !WildcardGroup_L --vss \
--s3r S3-REGION --s3p spAmazonS3 --s3b S3-BUCKET-NAME \
--s3k S3-UPLOAD-KEY-ID --s3s S3-UPLOAD-KEY --zip $env:COMPUTERNAME
```
A second command line is that for a smaller collection with a decentralised scanning component. These components are called modules. This active script will collect evidence, run modules<sup>[2](#footnote2)</sup> and upload the collected evidence with the output of the modules to an S3 bucket.  
```shell
--tsource C: --tdest C:\WildcardGroup\%d%m --tflush --target !WildcardGroup_XS --vss \
--msource C: --mdest C:\WildcardGroup\%d%m --zm true --module chainsaw_A,hayabusa_L,hayabusa_M,hayabusa_Sigma,loki_yara \
 --s3r S3-REGION --s3p spAmazonS3 --s3b S3-BUCKET-NAME --s3k S3-UPLOAD-KEY-ID --s3s S3-UPLOAD-KEY
```
A last example is an example on how to create a local passive collection and store it locally as a zip file in C:\WildcardGroup folder, which requires manually upload to an S3 bucket. This is the same command line as in the _kape.cli file of the Server L package.
```shell
--tsource C: --tdest C:\WildcardGroup\%d%m --tflush --target !WildcardGroup_L --zip $env:COMPUTERNAME
```
`--tflush` empties the destination folder before the collection starts. Because the folder is named after the date, running KAPE twice on the same day overwrites the first collection.

Refer to the [Upload](Upload-EN) page to manually upload the resulting files from another machine.

If anything like the first two commands is used there is no need to upload files afterwards to Wildcard Group as the data will already be uploaded to the relevant bucket. If a local collection has been done as a system might be isolated or air gapped the zip file needs to be transported to an engineering station and uploaded manually afterwards.

### KAPE Custom Packages
* [WildcardGroup_L](https://github.com/WildcardGroup/KAPE/blob/main/KAPE%20WildcardGroup%20-%20Server%20L.zip)
* [WildcardGroup_XS](https://github.com/WildcardGroup/KAPE/blob/main/KAPE%20WildcardGroup%20-%20Server%20XS.zip)


***

<sup><a name="footnote1">1</a></sup>: The environment variable is not read properly in this case. When running the command line written out, replace the argument --zip $env:COMPUTERNAME with --zip %COMPUTERNAME% in case you use cmd  
<sup><a name="footnote2">2</a></sup>: The modules here are a tree sigma scans and a yara scan.