This script can be used to sync files up or down from the cloud.  There are a few options available when executing the script.

You can view or download the script from this link (click on RAW to download):

[[SF PowerShell Sync|https://github.com/citrix/ShareFile-PowerShell/blob/master/Samples/SFPSCLI.ps1]]

To load the script into PowerShell use

`.'C:\Users\Keith\Documents\PowerShell Scripts\SFPSCLI.ps1'`
               
This example will take all of the items in the folder with ID fobb6e77-b3cd-4cdd-b407-029826641fa4 and pull them down into the local directory C:\tmp\CT recursively, and then it will delete the files in the cloud

`SFPS -l "C:\tmp\CT" -sf "fobb6e77-b3cd-4cdd-b407-029826641fa4" -down -recursive`
 

Options
* -ShareFileFolderID – Folder Id to sync to or from
* -LocalPath – local path to sync to or from
* -sf – same as ShareFileFolderID
* -l – same as localpath
* -deep – switch parameter to recursively sync
* -recursive – same as deep
* -move – deletes local or cloud after sync
* -keepfolders – when combined with move keeps the folder structure
* -login – path to your sfps file - if not specified creates default file using webpop, if specified but not found it will create using webpop
* -up - sync up to cloud
* -down - download to local
* -upload - same as up
* -download - same as down
* -strict – deletes files and directories before sync so that only exact copies exist
* -overwrite – when syncing down will force the local copy to be overwritten with cloud