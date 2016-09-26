Creating two new nodes with https://github.com/18F/azure-sandbox/blob/pdb/installers/dsc/vms/Two-NewSQLNodes.ps1

Trying to automate 18faz-sql1 with https://azure.microsoft.com/en-us/documentation/articles/automation-dsc-onboarding/ 

> In the Azure portal, click Browse -> Virtual machines (classic). Select the Windows VM you want to onboard. On the virtual machine’s dashboard blade, click All settings -> Extensions -> Add -> Azure Automation DSC -> Create.

In that tile, need to add Registration URL, Registration Key, Request ID.  The values for the first two are avilable in Portal -> Azure Automation account - user18faz -> Manage Keys (or the Key icon).  The RequestID: Any value can be used, must be uniq every time you register a node.  Using `18faz-sql1-20160926`

