
```
choco install windowsazurepowershell
Add-AzureAccount
Select-AzureSubscription "Free Trial"
Get-AzureVm # list vms
# my vm included one named win2012copy2, so

Get-AzureWinRMUri -ServiceName win2012copy2
```

Following on from https://www.opsgility.com/blog/windows-azure-powershell-reference-guide/introduction-remote-powershell-with-windows-azure/
the next bit is to get the credentials right.

```
# Set Up Credentials
$pwd = "secret"
$user = "azure"
$credential = New-Object System.Management.Automation.PSCredential($user, $secPassword)

# Import Self-Signed cert
$x509 = Get-AzureCertificate -ServiceName win2012copy2
$x509.data | Out-File x509data
Import-Certificate .\x509data  -CertStoreLocation cert:\CurrentUser\Root

# Start Session!
Enter-PSSession -ConnectionUri $uri -Credential $credential
```
