
A useful link: https://www.opsgility.com/blog/windows-azure-powershell-reference-guide/introduction-remote-powershell-with-windows-azure/  The tooling has improved since that was written, but the ideas are about right.

Get the tools installed. The Powershell window may unexpectedly close during this install, it still seems to work.
```
choco install windowsazurepowershell
```

If you have never opened IE, open it now and accept the default configuration so that the following steps work.

Set up with Azure credentials and make sure the plumbing works:

```
Add-AzureAccount # opens IE for authentication
Select-AzureSubscription "Free Trial"
Get-AzureVm # list vms
# my vm included one named win2012copy2, so
```

Get the WinRM endpoint:
``` 
$uri = Get-AzureWinRMUri -ServiceName win2012copy2
```


Set Up Credentials
```
$pwd = "secret"
$securePwd = $pwd | ConvertTo-SecureString -AsPlainText -Force
$user = "azure"
$credential = New-Object System.Management.Automation.PSCredential($user, $securePwd)
```

Import Self-Signed cert
```
$x509 = Get-AzureCertificate -ServiceName win2012copy2
$x509.data | Out-File x509data
Import-Certificate .\x509data  -CertStoreLocation cert:\CurrentUser\Root
```

Start Session!
```
Enter-PSSession -ConnectionUri $uri -Credential $credential
```

Next: [remote-dsc-in-azure](./remote-dsc-in-azure)

All commands, in case my edit above are wrong
```
Add-AzureAccount
Get-AzureSubscription
Select-AzureSubscription "Free Trial"
G
Get-AzureVM
Get-AzureWinrmuir
Get-AzureWinRMUri
Get-AzureWinRMUri -ServiceName win2012copy2 -Name win2012copy2
Get-AzureWinRMUri -ServiceName win2012copy2
$uri = Get-AzureWinRMUri -ServiceName win2012copy2
Enter-PSSession -ConnectionUri $uri
Enter-PSSession -ConnectionUri $uri -Credential azure -UseSSL
Enter-PSSession -Help
Get-Help Enter-PSSession
gc $PROFILE
Enter-PSSession -ConnectionUri $uri -Credential azure -UseSSL
Enter-PSSession -ConnectionUri $uri -Credential azure -UseSSL
Get-Help Enter-PSSession
Enter-PSSession -ConnectionUri $uri -Credential azure -UseSSL
$uri
Enter-PSSession -ConnectionUri $uri.AbsoluteUri -Credential azure -UseSSL
Enter-PSSession -ConnectionUri $uri.AbsoluteUri -Credential azure -UseSSL -Computername win2012copy2
Enter-PSSession -ConnectionUri $uri.AbsoluteUri -Credential azure -UseSSL -Computername win2012copy2
$pwd = "myob"
$secPassword = ConvertTo-SecureString $pwd -AsPlainText -Force
$user = "azure"
$credential = New-Object System.Management.Automation.PSCredential($user, $secPassword)
$credential
Enter-PSSession -ConnectionUri $uri -Credential $credential
man Install-AzureRmServerManagementGatewayProfile
Import-Certificate
get-help Import-Certificate
Get-AzureCertificate -ServiceName win2012copy2
$x509 = Get-AzureCertificate -ServiceName win2012copy2
$x509.data
$x509.data | Out-File x509data
Import-Certificate .\x509data
get-help Import-Certificate
Import-Certificate .\x509data  -CertStoreLocation cert:\CurrentUser\Root
Enter-PSSession -ConnectionUri $uri -Credential $credential
$credential = New-Object System.Management.Automation.PSCredential($user, $secPassword)
Get-Host
get-hostname
$env:COMPUTERNAME
Enter-PSSession -ConnectionUri $uri -Credential $credential
```