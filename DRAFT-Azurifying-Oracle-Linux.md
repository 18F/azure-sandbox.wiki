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