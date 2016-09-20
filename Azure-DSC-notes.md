[foo](bar)
[foo](bar)

Links:

[https://azure.microsoft.com/en-us/documentation/articles/virtual-machines-command-line-tools/](Azure CLI commands in Azure Service Management mode)

https://github.com/Azure/packer-azure

[https://azure.microsoft.com/en-us/documentation/articles/virtual-machines-windows-classic-capture-image/](How to save an image for re-use in Azure classic)

Work so far:
- standup Win2012r2 in Azure
- install choco and then powershell 5
- sysprep image
- copy as Win2012r2WPSAtom
- bring up as win2012copy


Next steps:
- RDP to box
- Git clone the DSC
- Run it

Then:
- Fresh copy
- Do it via Automation -- Can this be done w/ Powershell from MacOS

Interesting aside:
```
brew cask install Caskroom/cask/powershell
```