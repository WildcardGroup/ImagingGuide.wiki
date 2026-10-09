## Een snapshot maken in Hyper-V via PowerShell
Open op de virtualisatiehost een PowerShell-venster als administrator en voer het volgende commando uit.
```PowerShell
New-VMSnapshot -Name "Infected" -VMName "YourVirtualMachineName" -Description "YourDescription" -Confirm:$false
```
