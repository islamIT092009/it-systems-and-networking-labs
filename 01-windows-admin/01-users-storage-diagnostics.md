#Sesson 1: Local users and groups administration
in every company we use PoLP ( Principle of Least Privilege ) where every employee gets enough permissions to do his tasks ( edit files, respond to emails etc... ) and put limits for the user to protect the desktop or even the company from anexpected malwares and protect other users files.

##Types of main Windows accounts
Administrator: He get all permissions to Install/Uninstall apps-softwares, add or delete users, edit registry, control disks.
Standard user: He can operate the desktop with permissions he got from the Administrator Like using the installed apps and save files in his personal directory. taking actions by S.U ( Standard User ) will show a system message asks for the Admin password.
Built-in Accounts: This type of windows account is an integrated accounts in windows like the default Administrator account and guest, these account are off and cant be used for safety reasons.

##Main commands to control local users and groups Admin :
to add a user : `net user test pass1234! /add`
to check the user in the local users group : `net user test`
to remove a user : `net user test /delete`
to promote the user to an Administrator : `net localgroup Administrators test /add`
to remove a user from Administration : `net localgroup Administrators test /delete`
#Sesson 1 Closed
