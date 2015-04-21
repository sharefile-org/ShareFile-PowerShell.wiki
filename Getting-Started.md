# Welcome to the ShareFile PowerShell SDK wiki

## System Requirements
#####Step 1: .NET Framework
The PowerShell SDK requires <a href="http://msdn.microsoft.com/en-us/library/5a4x27ek(v=vs.110).aspx" target="_blank">.NET 4.5 or later</a>. This [Microsoft article](https://msdn.microsoft.com/en-us/library/hh925568%28v=vs.110%29.aspx) explains how to check which version you currently have installed or you can go to [this site](http://smallestdotnet.com/) that will detect what version you have automatically.

#####Step 2: PowerShell version
The PowerShell SDK requires <a href="http://social.technet.microsoft.com/wiki/contents/articles/21016.how-to-install-windows-powershell-4-0.aspx" target="_blank">PowerShell 4 or later</a>. You can check your current version by running the following command from within PowerShell (make sure the number under Major is > 4):

    $PSVersionTable.PSVersion

#####Step 3: Install PowerShell SDK
Once you have the pre-requisites, you can install the ShareFile SDK from [here](https://github.com/citrix/ShareFile-PowerShell/releases).

##Using ShareFile in PowerShell
#####Step 1: Register
To use the snap-in with your scripts, you will need to load it into a session. The best way to do this and get all the built-in formatting would be with this command:

    Add-PSSnapIn ShareFile

#####Step 2: Authenticate
To login to your ShareFile account, you can use this command:

    New-SfClient -Name "C:\Users\Username\Documents\MySubdomain.sfps"

>Note: The name provided here will be used to save the oAuth token for this connection. If you don't want to specify a full path, the file will be automatically created in "C:\Windows\System32\WindowsPowerShell\v1.0" (assuming you have access.) Subsequent scripts can access this user session without requiring an interactive user login or putting a password in your script. You should protect this token file as if it were credentials, though it can be revoked in the ShareFile application independent of a password if there is ever a concern of inappropriate access.

>You can load this token file in scripts with a command like this (saving the session into a variable called $sfClient for use in other calls):

    $sfClient = Get-SfClient –Name "C:\Users\Username\Documents\MySubdomain.sfps"

#####Step 3: Call the API
Once you have an authenticated session, you can make calls to the API as follows:

    Send-SFRequest –Client $sfClient –Method GET –Entity Users

or

    Send-SFRequest –Client $sfClient –Method GET –Entity Items


That is all you need to get started with accessing ShareFile via Powershell. Documentation for the ShareFile API entity model is available here:
https://api.sharefile.com

---

##OData
ShareFile leverages a standards-based protocol called OData for accessing objects. You can learn more about OData [here](http://www.odata.org/) and there is a page on details specific to ShareFile [here](http://api.sharefile.com/rest/index/odata.aspx). Using the [OData System Query Options](http://www.odata.org/documentation/odata-version-2-0/uri-conventions#SystemQueryOptions), you can get fine-grained control over the data returned to you. Here are some examples:


##Provider Integration
This snap-in also includes a provider that will allow you to access ShareFile content from within your scripts. This is useful for scripting out sync tasks that need to run unattended or to sync specific folders or in specific ways (like unidirectional sync or to access network shares.)

Create the provider:

    New-PSDrive -Name sf -PSProvider ShareFile -Root / -Client $sfClient

Access the provider:

    Set-Location sf:

Copy files to/from ShareFile:

    Copy-SFItem sf:/Folder/Folder C:\LocalFolder
    Copy-SFItem C:\LocalFolder\* sf:/Folder

>Note: You can also use del (Remove-Item), cd (Set-Location), and dir (Get-ChildItem) once the provider is created.