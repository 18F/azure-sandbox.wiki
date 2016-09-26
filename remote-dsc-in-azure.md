Previous [Azure-and-PSRemote](Azure-and-PSRemote)

Interesting Link: https://azure.microsoft.com/en-us/documentation/articles/automation-dsc-onboarding/

Repeating the from previous page, set  `$uri`, `$credential`,  with:

```
$target = "18faz-sqls1"
$uri = Get-AzureWinRMUri -ServiceName $target

$user = "18fazure"
$pwd = "secret"
$securePwd = $pwd | ConvertTo-SecureString -AsPlainText -Force
$credential = New-Object System.Management.Automation.PSCredential($user, $securePwd)
```

Import SSL cert:
```
Get-AzureCertificate -ServiceName $target |
  select Data |
  Import-Certificate  -CertStoreLocation cert:\CurrentUser\Root
```

Create Common Information Management Session (CimSession)
```
$option = New-CimSessionOption -SkipCNCheck -UseSSL -SkipRevocationCheck -SkipCACheck
$cs = New-CimSession -ComputerName $uri.host -Credential $credential -SessionOption $option
```

Compile PS file into MOF, then run DSC:
```
vim azure-sandbox/dsc/washere.ps1  # Adjust "AllNodes" Data
azure-sandbox/dsc/washere.ps1
Start-DscConfiguration -Path .\DSCConf1 -Verbose -Force -CimSession $cs -Wait
```

Verify that it worked
```
Enter-PSSession -ConnectionUri $uri -Credential $credential
ls c:\  # See "dsc_was_here"
```


Complete script:

```
$dscPath = ".\DSConf1"
$target = "win2012copy2"
$user = "azure"
$pwd = "secrect"


$ErrorActionPreference = "Stop"

Write-Verbose "Setting uri and credentials"
$uri = Get-AzureWinRMUri -ServiceName $target
$securePwd = $pwd | ConvertTo-SecureString -AsPlainText -Force
$credential = New-Object System.Management.Automation.PSCredential($user, $securePwd)
Write-Verbose "uri: $uri.host"

Write-Verbose "Starting SSL cert import"
$certTempFile = [IO.Path]::GetTempFileName()
Get-AzureCertificate -ServiceName $target |
  select -Expand Data |  Out-File $certTempFile
Import-Certificate  $certTempFile -CertStoreLocation cert:\LocalMachine\Root
rm $certTempFile


Write-Verbose "Setting up Session in CIM"
$sessionOption = New-CimSessionOption -SkipCNCheck -UseSSL -SkipRevocationCheck -SkipCACheck
### Note use of -Port $uri.port -- Not all nodes in azure come with 5986 as the configured port
$cs = New-CimSession -ComputerName $uri.host -Port $uri.port -Credential $credential -SessionOption $sessionOption

Write-Verbose "Starting DSC"
Start-DscConfiguration -Path $dscPath -Verbose -Force -CimSession $cs -Wait
```


Next [DSC Bootstrapping in Azure](dsc-bootstrapping-in-azure)