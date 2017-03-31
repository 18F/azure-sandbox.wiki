This is an amalgam of several sets of notes I need to consolidate:

---------------

# Miscellaneous networkInterfaces

## Getting a usable OEL image into Azure.

The OEL image I uploaded was a dynamic disk, not a fixed disk.

When I tried to spin it up I got (errors) which I tracked down to the
requirement that VHD images be Fixed size, not dynamic.

Ok, so this help article,
https://docs.microsoft.com/en-us/azure/virtual-machines/virtual-machines-linux-oracle-create-upload-vhd, links to this one:
https://docs.microsoft.com/en-us/azure/virtual-machines/virtual-machines-linux-classic-create-upload-vhd, but that one
tells me to read: https://docs.microsoft.com/en-us/azure/virtual-machines/virtual-machines-linux-upload-vhd

## VHD utils

One solution is the GoLang-based azure-vhd-utils. So I spun up an ec2 Linux box, installed `azure-cli` and Go,
downloaded the OEL image with:

```
az storage blob download --account-name ${agency}devstorageva -c vhdimages -n "Oracle Linux.vhd" -f OEL.vhd --verbose
```

I got VHD tools from https://github.com/Microsoft/azure-vhd-utils and did the GOLANG install and setup for Linux, then finally tried:

```
azure-vhd-utils upload \
   --localvhdpath     ./OEL.vhd \
   --stgaccountname   ${agency}devstorageva \
   --stgaccountkey    'accountkey==' \
   --containername    vhdimages \
   --blobname         OEL.vhd
```

But that fails with `lookup devstorageva.blob.core.windows.net on 172.31.0.2:53: no such host`

Grrr - it defaults to commercial Azure and there's no support for usgovcloudapi.net in the code
or apparently in the underlying https://github.com/Azure/azure-sdk-for-go

## qemu-image convert

I should be able to use the `qemu-image convert` command, right.  Not on AmazonLinux. Had to switch to an Ubuntu image because AmazonLinux didn't have Qemu in the repo

Some hints from https://blogs.msdn.microsoft.com/virtual_pc_guy/2015/06/22/handy-tool-for-converting-kvm-vmware-images-to-hyper-v/ let's do:

```
qemu-img convert -f vpc -O vpc -o subformat=fixed OEL.vhd OELfixed.vhd
```

Which creates 128Gb image. See also https://bugs.launchpad.net/qemu/+bug/1490611, which means there may be bugs in Qemu, to
be sure got the latest and tried again:

```
sudo add-apt-repository ppa:ci-train-ppa-service/2502
sudo add-apt-repository ppa:ci-train-ppa-service/2502
sudo apt-get update
sudo apt-get upgrade qemu-utils
qemu-img --version
> qemu-img version 2.5.0 (Debian 1:2.5+dfsg-5ubuntu10.10), Copyright (c) 2004-2008 Fabrice Bellard
```

2017-03-31 https://launchpad.net/ubuntu/+source/qemu/1:2.5+dfsg-5ubuntu10.10 is where to get the dpkg for amd64.

Trying with new option:

```
qemu-img convert -f vpc -O vpc -o subformat=fixed,force_size OEL.vhd OELfixedforce.vhd
```

## Uploading:

```
az storage blob upload --account-name ${agency}devstorageva -c vhdimages  \
> --type page --file OELfixedforce.vhd --name OELfixed.vhd --verbose
```

Uploads about 1.2Gb/minute, so this will take 100 minutes... :popcorn:


https://docs.microsoft.com/en-us/azure/virtual-machines/virtual-machines-linux-oracle-create-upload-vhd

## Getting OEL to run....


az vm boot-diagnostics enable --ids $(az vm list -g peterboelpoc2 --query "[].id" -o tsv) --storage rjfb3cdkttrbispecvm

```
setparams 'Oracle ...'
  load video
  set gfxpayload=keep
  insmod gzio
  insmod part_msdos
  insmod xfs
  set root='hd0,msdos1'
  if [ x$feature_platform_search_hint= xy ]; then
    search ...
  else
    search --no-floppy --fs-uuid --set=root 7ed6100a...7403e437e110
  fi
  linux16 /vmlinuz-3.10.0.327.36.3.el7.x86_64 root=/dev/mapper/ol-root ro crashkernel=auto rd.lvm.lv=ol/root rd.lvm=ol/swap rhgb quiet
  initrd16 /initramfs-3.10.0-327.36.3.el7.x86_64
```

```
setparams 'Oracle.. 0-rescue'
  load video
  insmod gzio
  insmod part_msdos
  insmod xfs
  set root='hd0,msdos1'
  if [ x$feature_platform_search_hint= xy ]; then
    search ...
  else
    search --no-floppy --fs-uuid --set=root 7ed6100a...7403e437e110
  fi
  linux16 /vmlinuz-0-rescue8409...ae29 root=/dev/mapper/ol-root ro crashkernel=auto rd.lvm.lv=ol/root rd.lvm.lv=ol/swap rhgb quiet

  initrd16 /initramfs-0-rescue8409...ae29.img
  ```

3.10.0-327.el7.x86_64 with Linux) 7.2 (and the newer kernel too)
```
dracut-initqueue timeout - starting timeout scripts
Could not boot.
/dev/mapper/ol-root does not exist
/dev/ol/root does not exist
/dev/ol/swap does not exist

Starting Dracut Emergency Shell...
Generating "/run/initramfs/rdsosreport.txt"
```

----
failed to inser module autofs4


I'd like to boot in non-rescue mode.
I'd like to get networking running....
`lspci` shows Ethernet controller is there....
`service network status` :
Configured: lo, eth0
Active: lo enp0s3


From http://forums.fedoraforum.org/showthread.php?t=288020
`dracut -f /boot/initramfs-$(uname -r).img $(uname -r)` (or other kernel)

We'll try that for 3.8.13-118.13.3.el7uek.x86_64

That worked!
```
kernel=3.8.13-118.13.3.el7uek.x86_64
dracut -f /boot/initramfs-$kernel.img $kernel
```

I'm only doing this for UEK and not the EL7 kernel because... it looks like from screenshots that
the EL7 kernel is booting inAzure.



## Working with disks/VHD

I don't see a way to mount VHDs from the CLI, using the portal

I can attach a new disk in the same storage account as the primary.

https://peterboelpocdisks635.blob.core.usgovcloudapi.net/vhds/peterb-ubuntu16-attachnew.vhd

My attempts to use existing fail, with unable to obtain lease, so trying to copy to
the same storage account with

 https://peterboelpocdisks635.blob.core.usgovcloudapi.net/vhds/peterb-ubuntu16-attachnew.vhd
https://${agency}devstorageva.blob.core.usgovcloudapi.net/vhdimages/AzureOELFixed.vhd
```
az storage blob copy start --verbose --verbose \
    --destination-blob azureoelfixed.vhd \
    --destination-container vhdimages \
    --account-name peterboelpocdisks635 \
    --source-account-name ${agency}devstorageva \
    --source-uri https://${agency}devstorageva.blob.core.usgovcloudapi.net/vhdimages/AzureOELFixed.vhd
```

```
source_account=${agency}devstorageva
source_container=vhdimages
destination_account=peterboelpocdisks635
destination_container=vhds
pattern="AzureOELFixed"

expiry_date=$(gdate -d '2 hours' -u +%Y-%m-%dT%H:%MZ)

sas_token=$(az storage container generate-sas \
    --account-name "$source_account" \
    --name $source_container \
    --permissions r \
    --expiry "$expiry_date" \
    --output tsv)

az storage blob copy start-batch --verbose --verbose \
    --account-name $destination_account \
    --destination-container $destination_container \
    --pattern "$pattern" \
    --source-container $source_container \
    --source-account-name $source_account \
    --source-sas "$sas_token" --dryrun
```
#     [--source-account-name]

Hi,

My goal: Have a working OEL system in Azure, starting from a "Hardened" VHD
provided to me.

Current status: I have the VHD uploaded, and the image boots, the boot-diagnostics
look ok, and I can SSH to the system, but not authenticate because I haven't set
up ssh-keys.  This system is called `oel-poc`

Current problem: I'd like to mount the VHD so I can fix the WAAgent config for ssh-keys.

**Option1**: Directly mount the AzureOELFixed VHD onto an Ubuntu VM I've set up, `peterb-ubuntu16`, and fix from there. I've tried this
through the portal by going to the VM, Disks, Attach Existing, .... It fails with:

"Provisioning failed. Failed to acquire lease while creating disk 'AzureOELFixed' using blob with URI https://${agency}devstorageva.blob.core.usgovcloudapi.net/vhdimages/AzureOELFixed.vhd. Blob is already in use.. AcquireDiskLeaseFailed"


**Option2**: Copy the VHD to the same storage account as my `peterb-ubuntu16` system, and then mount that VHD, and fix the authentication issues.  But I can't get the copy to work. I'm using this script:

```
source_account=${agency}devstorageva
source_container=vhdimages
destination_account=peterboelpocdisks635
destination_container=vhds
pattern="AzureOELFixed"

expiry_date=$(gdate -d '2 hours' -u +%Y-%m-%dT%H:%MZ)

sas_token=$(az storage container generate-sas \
    --account-name "$source_account" \
    --name $source_container \
    --permissions r \
    --expiry "$expiry_date" \
    --output tsv)

az storage blob copy start-batch --verbose --verbose \
    --account-name $destination_account \
    --destination-container $destination_container \
    --pattern "$pattern" \
    --source-container $source_container \
    --source-account-name $source_account \
    --source-sas "$sas_token"
```

It fails with 500 errors from the AzureAPI. See below.  It shouldn't do that -- 500 errors are bad.

**Option3**: Try the 'Reset Password' feature on the portal for the `oel-poc` VM.
That fails with:

```
Operation name
Failed to reset password
Time stamp
Fri Mar 03 2017 19:13:18 GMT-0500 (EST)
Event initiated by
-
Description
At least one resource deployment operation failed. Please list deployment operations for details. Please see https://aka.ms/arm-debug for usage details.
Virtual machine
oel-poc
```

**Option4***: Download the VHD to a local system and work with it there. But this is
fraught since the Fixed image is 128GB

HERE IS MY ASK: Help me get one of these options to work to mount and
change the VHD, or directly fix the authentication issues.

Here's the debug output from `az storage blob copy`

[Elided]

ANSWER: The template was using `"createOption" : "attach"` instead of `"createOption": "fromImage"`, see, e.g. http://www.codeisahighway.com/how-to-create-a-virtual-machine-from-a-custom-image-using-an-arm-template/

So the AzureOELFixed.vhd had a lease on it even when the VM was stopped.


# 10 March 2017

Adding SSH from https://raw.githubusercontent.com/azure/azure-quickstart-templates/master/101-vm-sshkey/azuredeploy.json

Git committed. template launch failed with:

```
"details": [
   {
     "code": "OSProvisioningInternalError",
     "message": "OS Provisioning failed for VM 'oel-poc' due to an internal error."
```

I can SSH but not authenticate. I'm guessing I didn't set up SSHD for key auth.

```
diff -u /mnt/root/root/archives/sshd_config sshd_config
--- /mnt/root/root/archives/sshd_config	2017-03-11 01:59:00.195388298 +0000
+++ sshd_config	2017-03-11 02:00:36.079773541 +0000
@@ -20,7 +20,7 @@
 #ListenAddress ::

 # The default requires explicit activation of protocol 1
-#Protocol 2
+Protocol 2

 # HostKey for protocol version 1
 #HostKey /etc/ssh/ssh_host_key
@@ -46,13 +46,13 @@
 # Authentication:

 #LoginGraceTime 2m
-#PermitRootLogin yes
+PermitRootLogin no
 #StrictModes yes
 #MaxAuthTries 6
 #MaxSessions 10

-#RSAAuthentication yes
-#PubkeyAuthentication yes
+RSAAuthentication yes
+PubkeyAuthentication yes

 # The default is to check both .ssh/authorized_keys and .ssh/authorized_keys2
 # but this is overridden so installations will only check .ssh/authorized_keys
@@ -74,9 +74,8 @@
 #IgnoreRhosts yes

 # To disable tunneled clear text passwords, change to no here!
-#PasswordAuthentication yes
+PasswordAuthentication no
 #PermitEmptyPasswords no
-PasswordAuthentication yes

 # Change to no to disable s/key passwords
 ```

-------

# Create a VM from a specialized VHD disk

<a href="https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2Fazure-quickstart-templates%2Fmaster%2F201-vm-specialized-vhd%2Fazuredeploy.json" target="_blank">
    <img src="http://azuredeploy.net/deploybutton.png"/>
</a>
<a href="http://armviz.io/#/?load=https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2Fazure-quickstart-templates%2Fmaster%2F201-vm-specialized-vhd%2Fazuredeploy.json" target="_blank">
    <img src="http://armviz.io/visualizebutton.png"/>
</a>

## Prerequisite 
- VHD file that you want to create a VM from already exists in a storage account.

```
NOTE

This template will create an additional Standard_GRS storage account for enabling boot diagnostics each time you execute this template. To avoid running into storage account limits, it's best to delete the storage account when the VM is deleted.
```

This template creates a VM from a specialized VHD. The VHD file can be located in a storage account using a tool such as Azure Storage Explorer http://storageexplorer.com/

If you are looking to accomplish the above scenario through PowerShell instead of a template, you can use a PowerShell script like below

##### Variables
    ## Global
    $rgName = "testrg"
    $location = "westus"

    ## Storage
    $storageName = "teststore"
    $storageType = "Standard_GRS"

    ## Network
    $nicname = "testnic"
    $subnet1Name = "subnet1"
    $vnetName = "testnet"
    $vnetAddressPrefix = "10.0.0.0/16"
    $vnetSubnetAddressPrefix = "10.0.0.0/24"

    ## Compute
    $vmName = "testvm"
    $computerName = "testcomputer"
    $vmSize = "Standard_A2"
    $osDiskName = $vmName + "osDisk"

##### Resource Group
    New-AzureRmResourceGroup -Name $rgName -Location $location

##### Storage
    $storageacc = New-AzureRmStorageAccount -ResourceGroupName $rgName -Name $storageName -Type $storageType -Location $location

##### Network
    $pip = New-AzureRmPublicIpAddress -Name $nicname -ResourceGroupName $rgName -Location $location -AllocationMethod Dynamic
    $subnetconfig = New-AzureRmVirtualNetworkSubnetConfig -Name $subnet1Name -AddressPrefix $vnetSubnetAddressPrefix
    $vnet = New-AzureRmVirtualNetwork -Name $vnetName -ResourceGroupName $rgName -Location $location -AddressPrefix $vnetAddressPrefix -Subnet $subnetconfig
    $nic = New-AzureRmNetworkInterface -Name $nicname -ResourceGroupName $rgName -Location $location -SubnetId $vnet.Subnets[0].Id -PublicIpAddressId $pip.Id

##### Compute

    ## Setup local VM object
    $cred = Get-Credential
    $vm = New-AzureRmVMConfig -VMName $vmName -VMSize $vmSize

    $vm = Add-AzureRmVMNetworkInterface -VM $vm -Id $nic.Id

    $osDiskUri = "https://test.blob.core.windows.net/vhds/osdiskforlinuxsimple.vhd"
    $vm = Set-AzureRmVMOSDisk -VM $vm -Name $osDiskName -VhdUri $osDiskUri -CreateOption attach -Linux

    ## Create the VM in Azure
    New-AzureRmVM -ResourceGroupName $rgName -Location $location -VM $vm -Verbose -Debug

---------------

## 

## Specific steps to Azurify OEL 

The following are the steps I used on our Linux image from the following source:

https://docs.microsoft.com/en-us/azure/virtual-machines/virtual-machines-linux-oracle-create-upload-vhd

Recommended:
> it is recommended that you use standard partitions rather than LVM (often the default for many installations). This will avoid LVM name conflicts with cloned VMs, particularly if an OS disk ever needs to be attached to another VM for troubleshooting. LVM or RAID may be used on data disks if preferred.

**Swap**:
```
swapoff -a
vi /etc/fstab
shutdown -r now
```

**Addons Enabled**

Change `/etc/yum.repos.d/public-yum-ol7.repo` (can't copy/paste the patch, ugh)

**Kernel**

Note: UEK3 is now _recommended_ in Azure.

**3,4. Networking**

```
cat > /etc/sysconfig/networks <<END
NETWORKING=yes
HOSTNAME=localhost.localdomain
END

cat > /etc/sysconfig/network-scripts/ifcfg-eth0 <<END
TYPE=Ethernet
BOOTPROTO=dhcp
IPV6INIT=no
DEVICE=eth0
ONBOOT=yes
PEERDNS=yes
USERCTL=no
END
```



**5. udev***

```
sudo ln -s /dev/null /etc/udev/rules.d/75-persistent-net-generator.rules
```

**6. chkconfig network**

No-op. Already set for runlevels 2345

**6.1 networking**

Networking wasn't working on VBox. OEL7 uses `enp0s3` instead of `eth0`
so copied

```
cat ifcfg-eth0 | sed 's/eth0/enp0s3/' > ifcfg-enp0s3
```

NB: later did the same thing with enp0s8 for host-only

**7. python-pyasn1**

After 6.1 above, `yum install python-pyasn1` works

**8. Updates**

Skipping - 258 packages, 268 MB to install

**9. Boot param**

```
cat /etc/default/grub |
  sed 's/crashkernel=auto//' |
  sed 's/rhgb quiet/rootdelay=300 console=ttyS0 earlyprintk=ttyS0 net.ifnames=0/ >
  /etc/default/grub.new
```

**10. Rebuild grub**

grub2-mkconfig -o /boot/grub2/grub.cfg

**11. Enable SSH - already done**

(changing from NAT to Host-Only) Yay! I have ssh


**12. Linux azure agent**

```
yum install WALinuxAgent
systemctl enable waagent
```

**13. Do not create swap**

Already done

```
mv /etc/waagent.conf /etc/waagent.conf.orig
cat /etc/waagent.conf.orig |
  sed -e 's/ResourceDisk.EnableSwap=n/ResourceDisk.EnableSwap=y/' \
      -e 's/ResourceDisk.SwapSizeMB=0/ResourceDisk.SwapSizeMB=2048/' > /etc/waagent.conf
```
**14. Deprovision**

```
waagent -force -deprovision -verbose
export HISTSIZE=0
logout
```

Output:

```
WARNING! The waagent service will be stopped.
WARNING! All SSH host key pairs will be deleted.
WARNING! Cached DHCP leases will be deleted.
WARNING! root password will be disabled. You will not be able to login as root.
WARNING! /etc/resolv.conf will be deleted.
2017/03/02 19:08:01.733877 VERBOSE run cmd '/sbin/service waagent stop'
2017/03/02 19:08:01.940758 VERBOSE run cmd 'hostname localhost.localdomain'
2017/03/02 19:08:01.950915 INFO examine /proc/net/route for primary interface
2017/03/02 19:08:01.952083 INFO primary interface is [enp0s3]
2017/03/02 19:08:01.952515 INFO interface [lo] has flags [73], is loopback [True]
2017/03/02 19:08:01.952713 INFO interface [lo] skipped
2017/03/02 19:08:01.952962 INFO interface [enp0s3] has flags [4163], is loopback [False]
2017/03/02 19:08:01.953117 INFO interface [enp0s3] selected
```

## Getting to fixed disk:

scp

----

The Oracle Linux (OL) image we have is 
is a dynamic disk that isn't buld for deployment 
to a cloud environment.

This resource instantiates a Ubuntu 16.10 box
to provide a *workbench* where we can apply the 
necessary adjustments for the OL image to work.

 A few notes:
 - The Ubuntu box needs a recent version of `qemu-utils` to convert the .vhd from dynamic disk to fixed disk, per the bug report at https://bugs.launchpad.net/qemu/+bug/1490611. The binaries are from https://launchpad.net/ubuntu/+source/qemu/1:2.5+dfsg-5ubuntu10.10, the AMD64 build


 ```PS C:\Users\Peter.Burkholder\Projects\Azure_Infrastructure_Automation\AzureRM\Development> Get-AzureRMStorageAccount -ResourceGroupName devcoreva -Na
me ${agency}devinstallfilesva

> --resource-types sco --services b \
> --expiry $(gdate +"%Y-%m-%dT%H:%MZ" -u -d "2 hours")
o
```

```
Enable-Proxy
Login-AzureRMAccount -EnvironmentName AzureUSGovernment
$storageAccount = Get-AzureRMStorageAccount -ResourceGroupName devcoreva -Name ${agency}devinstallfilesva
$startTime = Get-Date
$expiryTime = $startTime.addHours(2)
$token =  New-AzureStorageContainerSASToken -Name ubuntu -Permission 'r' -StartTime $startTime -ExpiryTime $expiryTime -Context $storageAccount.context 

Write-Host "wget -o qemu-utils.dpk \"https://${agency}devinstallfilesva.blob.core.usgovcloudapi.net/ubuntu/qemu-utils_2.5%2Bdfsg-5ubuntu10.10_amd64.deb$token\""

```

-----------

Configuring the workbench system to correctly configure the Oracle Linux system is not feasible with our current resources. To back up a bit:

- our ultimate goal is to have a working Linux platform where we can install our Chef Server. We have at least two ways of getting there:
  - 1: ideally  we would start with an Azure marketplace image (Ubuntu, Debian, Redhat Linux), and harden appropriately
  - 2 less desirably, we would take a custom .VHD and apply the necessary changes that it can run in Azure

We are on the path for option 2. Our current option 2 status is that:
- I've received the OL VHD, which I'll call OracleLinux_phase0, which is in Azure at: https://${agency}devstorageva.blob.core.usgovcloudapi.net/vhdimages/Oracle%20Linux.vhd
- I've used Oracle VirtualBox on my GSA Mac GFE to mount the VHD and apply the steps outlined here: https://docs.microsoft.com/en-us/azure/virtual-machines/virtual-machines-linux-oracle-create-upload-vhd to create OracleLinux_phase1, which is at https://${agency}devstorageva.blob.core.usgovcloudapi.net/vhdimages/OracleLinux_phase1.vhd
- The next phase is convert the phase1 VHD from a dynamic disk to a fixed disk.
  - The Golang based utilities for this from Microsoft do not work with the AzureUSGovernment endpoints, as noted here: https://github.com/Microsoft/azure-vhd-utils/issues/43, and also as Azure Support Request 117033115540115
  - The remaining option to convert to fixed disk is to use Qemu utils - This requires a short-lived UbuntuLinux image that has:
    - Azure utilities
    - a recent version of qemu-utils
    - connectivity to the Azure storage accounts
  - The installation of qemu and azure-client has multiple package dependencies, so it's required that the Linux image have access to the appropriate package repositories to install not just the packages listed, but all the prerequisite dependencies.

Until such time as we can run Linux in an isolated resource group or subscription with package repository access, this work is blocked.
