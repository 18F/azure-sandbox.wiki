Creating two new nodes with https://github.com/18F/azure-sandbox/blob/pdb/installers/dsc/vms/Two-NewSQLNodes.ps1

Trying to automate 18faz-sql1 with https://azure.microsoft.com/en-us/documentation/articles/automation-dsc-onboarding/ 

> In the Azure portal, click Browse -> Virtual machines (classic). Select the Windows VM you want to onboard. On the virtual machine’s dashboard blade, click All settings -> Extensions -> Add -> Azure Automation DSC -> Create.

In that tile, need to add Registration URL, Registration Key, Request ID.  The values for the first two are avilable in Portal -> Azure Automation account - user18faz -> Manage Keys (or the Key icon).  The RequestID: Any value can be used, must be uniq every time you register a node.  Using `18faz-sql1-20160926`

I think the name is 'AzureAutomationDSC' but I don't see it listed when running `Get-AzureVMAvailableExtension`.

From here, I still need to 
- get install media to the target node
- get the additional DSC modules to the target node

Options:
* a: remote `net use` mounts.
  * get a publish settings files on my workstation
  * copy to remote node, use to authenticate to azure
  * then use DSC scripts to mount...
* b: Use archives
  * In https://channel9.msdn.com/Blogs/MVP-Azure/Azure-Automation-DSC-Part-3-Onboarding-Azure-Windows-Nodes demo of using `iwr` to fetch a zip file and save it as outfile, then use expand archives.

