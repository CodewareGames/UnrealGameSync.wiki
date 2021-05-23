# Configuring Perforce
---------------------------

## Recommended Server Settings
The following server settings is recommended but not required for UnrealGameSync

### Set Password Security Level

1. Open P4Admin.
2. Login into your server using the SuperUser account.
3. On the top menu bar go to Administration->Password Security Level... and select 3 (ticket-based authentication required) and press OK.

![screenshot](https://i.imgur.com/blaIc8p.jpeg)

### Set Server Configurations. 

1. Open P4V
2. Login as the SuperUser Account. (Do Not Create A Workspace. leave it as default (optional))
3. On the top menu bar go to Connection->Enviroment Settings make sure it's set to the SuperUser account and press OK.
4. Open CMD (Command Prompt) and enter the following commands.

**Disable Public User Account Creation**

`p4 configure set dm.user.noautocreate=2`

_If everything was set correctly you should get: For server 'any', configuration variable 'dm.user.noautocreate' set to '2'_

**Disable Unauthorized Viewing Of Perforce User List**

`p4 configure set run.users.authorize=1`

_If everything was set correctly you should get: For server 'any', configuration variable 'run.users.authorize' set to '1'_

**Disable Unauthorized Viewing Of Perforce Config Settings**

`p4 configure set dm.keys.hide=2`

_If everything was set correctly you should get: For server 'any', configuration variable 'dm.keys.hide' set to '2'_

_**If all commands were successful you can close CMD (Command Prompt) and P4V.**_


## Configure Depot
1. Open P4Admin.
2. Login into your server using the SuperUser account.
