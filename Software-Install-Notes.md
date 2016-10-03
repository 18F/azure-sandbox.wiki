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
        
    
# TFS

| Version | Requires |
| --- | --- |
| 2015 | SQL Server |

0. Launch Windows 2012 Server
1. Download TFS installer https://www.visualstudio.com/tfs/
2. Install Basic Server (for now, Full requires a separate SQL server)
3. It pretty much configures itself.

This install was easy.
This seems like it covers all important bases w.r.t. git projects, and should be a good replacement for github.

## New Team Project
Visit `http://tfs:8080/tfs/DefaultCollection/_admin` and click "New team project".  Select "Agile" and "Git".  I called it "TFS-test", this is the name for both the Project and the git repo.

You can also do this in VisualStudio, but don't do that.

## Command-line git
I don't understand git in the context of Visual Studio.

0. Install chocolatey, `choco install git`
1. `git clone http://tfs:8080/tfs/DefaultCollection/_git/TFS-test`
2. [x] Add, commit, push a README
3. [x] Push a new feature branch

This all works...

## Git Server
Sheesh, finally I found this dashboard: `http://tfs:8080/tfs/DefaultCollection/TFS-test/_dashboards`

Click 'CODE', or browse here: `http://tfs:8080/tfs/DefaultCollection/_git/TFS-test`.  This is the github-like site.

- [x] Checkout, Commit, Pull, Push, Branches
- [x] Pull requests with review, visual diff, online editor


