The application and script has been thoroughly tested in Powershell 4 and 5 and on Citrix and RDP/Windows Server.

All options/settings are customizable in the settings in the CSV config files.


App outputs the current status of a searched user, for example when disabled, account expiration date and lock status/time.

Accounts can be unlocked from the app.

Operating admin user must have permission to read password hash and encryption key(for removing operated user plaint-txt pw) files for example share location. I advice you grant access for the same built-in access groups as specified in the config-file.
This script-app enables deletion, disabling, renabling, password change, setting or reseting account expiration date, forcing reseting och setting password, 

Renabling the user gives you the options to clear any attribute, for example description, moving the account, when done exeuting, outputing the input data to any ntfs location to be used by a back-end script and enforce a password change on enable.

Disabling an account also give has the options to move the account, stamping its description and an optional timestamp, and/or clearing any attribut. 
It outputs all input data when done, to be used for example my back-end script CreateMailbox, which is versatile.

You can either generate a random password or enforce a password change.
Account expiration date can be cleared or set.


You can specify allowed account expirate date range in the config files. 
Also specify access and fallback groups in the config files and restrict access for the config file location to the same groups.


Management of secondary account type(e.g. admin accounts) has a button and somewhat prepared, but needs setting up in the app and back-end script, the same way as the first account type. 
The button is greyed and need to be enabled.


Compile UserAccOpsApp.ps1 into EXE. I use PS2EXE https://gallery.technet.microsoft.com/scriptcenter/PS2EXE-Convert-PowerShell-9e4e07f1 (Run with NoConsole parameter to build a Windows App without the Powershell console.)



