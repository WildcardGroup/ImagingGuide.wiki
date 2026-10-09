## Creating a snapshot from Hyper-V using PowerShell
On the virtualization host, open a PowerShell window as administrator and run the following command. 
```PowerShell
New-VMSnapshot -Name "Infected" -VMName "YourVirtualMachineName" -Description "YourDescription" -Confirm:$false
```
