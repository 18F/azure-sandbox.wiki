
```
choco install windowsazurepowershell
Add-AzureAccount
Select-AzureSubscription "Free Trial"
Get-AzureVm # list vms
# my vm included one named win2012copy2, so
https://github.com/18F/azure-sandbox/wiki/Azure-and-PSRemote
https://github.com/18F/azure-sandbox/wiki/Azure-and-PSRemote
https://github.com/18F/azure-sandbox/wiki/Azure-and-PSRemote
Get-AzureWinRMUri -ServiceName win2012copy2
```

Following on from https://www.opsgility.com/blog/windows-azure-powershell-reference-guide/introduction-remote-powershell-with-windows-azure/
the next bit is to get the credentials right.

```
Get-Help Enter-PSSession
```
