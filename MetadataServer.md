# MetadataServer
---------------------------
UnrealGameSync can communicate with a web service to share information between team members. While it can run without this being set up, some of the more powerful collaboration features will not be available:
* Surfacing build results and providing desktop notifications for build breakages
* Allowing users to mark changes as good and bad, and indicate to other team members that they're investigating a problem with the build
* Showing which users are synced to which changes

_**Source: [Epic Games Documentation](https://docs.unrealengine.com/en-US/ProductionPipelines/DeployingTheEngine/UnrealGameSync/Reference/index.html)**_

## Hosting On IIS (Recommended)
1. Download this Github Repo either thru git clone/fork or using the download button
2. Open the UnrealGameSync.sln solution
3. Right-click on the project MetadataServer and click on Publish
4. Select Folder as your Target, and click next
5. You can change the folder location of where the files will be exported but that's up to you, click on Finish.
6. Click on Edit Publish Profile (blue pen) behind Target Runtime, and set the following settings.
```
Deployment Mode: Framework-Dependent
Target Runtime: win-x64
```
7. Click on Publish.
8. Do the Steps in [Database Setup](#setup-database) before continuing.
9. 

![screenshot](https://i.imgur.com/OhFJAy5.gif)


## Run Without IIS
1. Download this Github Repo either thru git clone/fork or using the download button
2. Open the UnrealGameSync.sln solution
3. Right-click on the project MetadataServer and click on Build
4. Continue with [Setting Database Settings](#setting-database-settings)

## Database Setup
1. Open MySQL WorkBench
2. Click on file, Open MySql Script, navigate to this Github project on your computer, under MetadataServer you will see a Setup.sql select and click on open.
3. Click on Execute.

![screenshot](https://i.imgur.com/WEhX0C6.jpg)

4. On the top bar click on Server->Users and Privileges
5. Click on Add Account, and Fill in `Login Name` and `Password`
6. Click on the tab `Schema Privileges` and add an Entry for the schema `ugs_db`
In the publish directory you will find a file called `appsettings.json` open that with your favorite text editor, Under `ConnectionStrings` you will see `MySqlConnection` here we have to set our settings to connect to our MySql Database. (Do not use root account!!!)
