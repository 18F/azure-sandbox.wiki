The version used for install noted in each case below.  The installed version often differs from the versions specified in email...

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

# HP Fortify

| Version | Requires |
| --- | --- |
| |  |

I can't find a trial version of this to install.
http://www8.hp.com/us/en/software-solutions/static-code-analysis-sast/index.html
Only the SaaS version of HP Fortify is only available for trial 


# HP Quality Center / ALM

| Version | Requires |
| --- | --- |
| | 8g RAM |

**Q::** Why do we need this _and_ TFS?
Trial: http://www8.hp.com/us/en/software-solutions/quality-center-quality-management/try-now.html

I got this url from a customer service guy:
https://ssl.www8.hp.com/us/en/ssl/dlc/software_download.html?parentUrl=http%3A%2F%2Fwww8.hp.com%2Fus%2Fen%2Fsoftware-solutions%2Fquality-center-quality-management%2Ftry-now.html%3FcompURI%3Dtcm%3A245-1674356&fv=FLEX2%20SW3&jumpid=va_2x395qkjhp_AID-510081341&origin_id=510081341&subbu=TSG.Software&simpletitle=try%20now%2F%20hp%20quality%20center%20and%20management%20software&compURI=tcm%3A245-1674356&analytics_page_name=3.0&parentPageName=3.0&st=%2Fus%2Fen%2Fsoftware-solutions%2Fquality-center-quality-management&wsi=R11374&bu=TSG&metrics_asset_value=EB&as=software&lang=en&cc=us&prodNumber=T7333GAE&siebelid=7738&resouce_type=Trial%20Software&cpt_resource_type=hp.resource_type.software_trial.label&doctitle=HPE%20Quality%20Center%20%26%20ALM%20Octane%2012.50%20SW%20E-Media&sectionid=software&autoSubmit=true

Having trouble installing HP ALM b/c I don't have 8G of avail. memory.

# Solar Winds

| Version | Requires |
| --- | --- |
| 10.5? | SQL Server |

Version 10.5 seems to map to SolarWinds **Network Performance Monitor**. AKA "Orion", I think.
[PDF Admin Guide](https://support.solarwinds.com/@api/deki/files/10232/NPM_Administrator_Guide.pdf/)

Current version of NPM is v12.  Could only find mention of v10.5, so installed v12.

Install seemed msi based in the end, only clicked 'Next'.  Particularly slow.

It works... It runs mostly as a web app, also installs a couple dozen other related programs.
Similar to SCCM I'm not sure how to configure/run this after install.


# Nipper

| Version | Requires |
| --- | --- |
| 2.5.0.4510 | |

AKA "Nipper Studio"

Must register to get a trial download key: https://www.titania.com/user

Typical .exe clickthrough installer, used all defaults.
I'm not sure how to use Nipper but it runs just fine.

# App Detective

| Version | Requires |
| --- | --- |
| 8.5 | SQL Server |

https://www.trustwave.com/Products/Database-Security/AppDetectivePRO/

msi based installer, all defaults used.
This one required a reboot in the middle of the installer:  run installer, reboot, re-run installer.

Not sure how to use AppDetective but it runs.

# AppScan

| Version | Requires |
| --- | --- |
| 9.0.3.2 |  |

IBM product, much registration required for demo
http://www-03.ibm.com/software/products/en/appscan

Long install.
Another scanner, runs ok.

# ArcSight Logger

| Version | Requires |
| --- | --- |
| 2 | |

AKA Arcsight Data Platform
http://www8.hp.com/us/en/software-solutions/siem-data-collection-log-management-platform/index.html

Most of the install files seem like they're for *nix not Windows.

This does not seem like a windows tool
http://keremozt.blogspot.com/2015/07/siem-deployment-installing-hp-arcsight-smartconnector-on-windows.html

There does appear to be some windows support via "Smart Connectors", also mentioned in the link above.

# Nessus

| Version | Requires |
| --- | --- |
| 6.8.1 | |

https://www.tenable.com/products/nessus/select-your-operating-system
I was able to 'ignore' some errors during the msi install process.
Register for 'home' to get activation code: https://www.tenable.com/products/nessus-home

Runs as a web-app on localhost.  Works.