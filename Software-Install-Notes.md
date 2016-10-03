# SCCM
| Version | Requires |
| --- | --- |
| 2012 SP2 | SQL Server, Active Directory Server |

Mostly via
https://blogs.technet.microsoft.com/keithmayer/2013/06/24/step-by-step-build-a-free-system-center-2012-configuration-manager-sp1-lab-in-the-cloud/
.  See full article for specifics

SCCM depends heavily on both **ActiveDirectory** and **SQL Server**.
These notes cover installing a local SQL server -- we will be using some standalone SQL server for the real production install.  Also, I'm sort of assuming that there is an existing ActiveDirectory server that we'll be using.


This was all point-and-click work, via the following steps.  Many more details in the link above.

0. Create 'SCCM' Resource Group, **put all following resources into it**.
0. Create 'SccmNet' Virtual Network.
0. Create "SccmAD' Virtual Machine Win2012R2DC, Small, View properties ensure privateIP = 10.0.0.4
    0. Create and attach a new Disk
	0. RemoteDesktop into VM
	    0. Format new Drive
 	    0. Install and Configure 'Active Directory Domain Services' Role, many notes in the
  "Prerequisites" section of the link above.
        0. Yay we have an AD server maybe?
0. Set 10.0.0.4 as the Virtual Network's DNS Server        
0. Create "Sccm01" Virtual Machine, Win2012R2DC, Medium
    0. Create and attach a Disk
    0. RD into VM
        0. Format new Drive
        0. Join new AD Network & Reboot
    0. RD back into VM with AD using DOMAN\user as user
        0. Install a bunch of Server features
        0. D/L & Install a bunch of other software
0. RD Back into AD node and configure access / Service Users
0. Back to SCCM and install SQLServer and ADK
0. Install SCCM!!!
        
    



