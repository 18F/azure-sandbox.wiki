[Previous Azure-and-PSRemote](Azure-and-PSRemote)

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
