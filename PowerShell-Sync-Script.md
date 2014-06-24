This script can be used to sync files up or down from the cloud.  There are a few options available when executing the script.

To load the script into PowerShell use
.'C:\Users\Keith\Documents\PowerShell Scripts\SFPSCLI.ps1'
               
This example will take all of the items in the folder with ID fobb6e77-b3cd-4cdd-b407-029826641fa4 and pull them down into the local directory C:\tmp\CT recursively, and then it will delete the files in the cloud
SFPS -l "C:\tmp\CT" -sf "fobb6e77-b3cd-4cdd-b407-029826641fa4" -down -recursive -move
 