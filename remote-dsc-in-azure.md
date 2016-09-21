[Previous Azure-and-PSRemote](Azure-and-PSRemote)

Use from previous page: `$uri`, `$credential`, 

Confirm PSSession:
```
Enter-PSSession -ConnectionUri $uri -Credential $credential
exit  # To return to host machine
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
