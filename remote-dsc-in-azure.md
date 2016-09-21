```
 114 git push origin HEAD
 115 get-history
 116 Enter-PSSession -ConnectionUri $uri -Credential $credential
 117 git status
 118 Start-DscConfiguration -Path .\DSCConf1 -Verbose -Force -ComputerName win2012copy2 -Wait
 119 git status
 120 $cs = New-CimSession -ComputerName win2012copy2 -Credential $credential
 121 $option = New-CimSessionOption -SkipCNCheck -UseSSL
 122 $cs = New-CimSession -ComputerName win2012copy2 -Credential $credential -SessionOption $option
 123 $uri
 124 $cs = New-CimSession -ComputerName $uri.host -Credential $credential
 125 $option = New-CimSessionOption -SkipCNCheck -UseSSL -SkipRevocationCheck -SkipCACheck
 126 $cs = New-CimSession -ComputerName $uri.host -Credential $credential -SessionOption $option
 127 Start-DscConfiguration -Path .\DSCConf1 -Verbose -Force -ComputerName win2012copy2 -Wait
 128 Start-DscConfiguration -Path .\DSCConf1 -Verbose -Force -CimSession $cs -Wait
 129 vim .\washere.ps1
 130 .\washere.ps1
 131 Start-DscConfiguration -Path .\DSCConf1 -Verbose -Force -CimSession $cs -Wait
 132 get-history 40
 133 get-history -40
```