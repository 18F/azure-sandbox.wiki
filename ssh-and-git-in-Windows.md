```
choco install git
choco install vim
choco install poshgit
vim $PROFILE
```

Append to $PROFILE:

```
$env:path += ";" + (Get-Item "Env:ProgramFiles(x86)").Value + "\Git\bin"
```

Open new powershell windows

```
ssh-keygen # set up new ssh keypair
# Add keypair to GitHub
Start-SSH-Agent  # Posh starts SSH-Agent
ssh-add 
git clone git@github.com:18F/azure-sandbox.git 
```