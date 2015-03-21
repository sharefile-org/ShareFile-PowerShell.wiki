# Welcome to the ShareFile PowerShell SDK wiki

This wiki provides examples for using the PowerShell SDK.

Click [[Getting Started]] and we will walk you through the basics or look below for a sample script that sounds similar to what you would like to do.


#Sample Scripts
* General

* User Provisioning
  * Create Users  [[View|https://github.com/citrix/ShareFile-PowerShell/blob/master/Samples/CreateUsers.ps1]] / [[Download|https://github.com/citrix/ShareFile-PowerShell/raw/master/Samples/CreateUsers.ps1]] - This script takes an exported list of contacts (in CSV format) and loads these contacts into your account as client users as well as the Shared Address Book.
  * Delete Users  [[View|https://github.com/citrix/ShareFile-PowerShell/blob/master/Samples/DeleteUsers.ps1]] / [[Download|https://github.com/citrix/ShareFile-PowerShell/raw/master/Samples/DeleteUsers.ps1]] - This script will delete users from a .csv file and can be used in conjunction with the Find Disabled Users script.

* Reporting
  * Storage Report [[View|https://github.com/citrix/ShareFile-PowerShell/blob/master/Samples/StorageReport.ps1]] / [[Download|https://github.com/citrix/ShareFile-PowerShell/raw/master/Samples/StorageReport.ps1]] - This script will output storage details for all items in shared folders and user home folders stored in the account.
  * Find Disabled Users  [[View|https://github.com/citrix/ShareFile-PowerShell/blob/master/Samples/DisabledUsers.ps1]] / [[Download|https://github.com/citrix/ShareFile-PowerShell/raw/master/Samples/DisabledUsers.ps1]] - This script can be used to find all the disabled users in an account, and then it exports the users to a file. It can be modified to find all users with a specific attribute.
  * Find Users by Company [[View|https://github.com/citrix/ShareFile-PowerShell/blob/master/Samples/FindUsersByCompany.ps1]] / [[Download|https://github.com/citrix/ShareFile-PowerShell/raw/master/Samples/FindUsersByCompany.ps1]] - This script will return all users matching a passed in company name.

Note: The download links above will link directly to the script, but you may need to right-click and select Save As to save it to your local drive.