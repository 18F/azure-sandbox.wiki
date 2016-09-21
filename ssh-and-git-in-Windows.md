```
choco install git
choco install vim
choco install poshgit
vim $PROFILE
```

Append to $PROFILE:

```
$env:path += ";" + (Get-Item "Env:ProgramFiles").Value + "\Git\usr\bin"
```

Open new powershell windows

```
ssh-keygen # set up new ssh keypair
# Add keypair to GitHub, on your User Account
Start-SSH-Agent  # Posh starts SSH-Agent
ssh-add
git clone git@github.com:18F/azure-sandbox.git 
```