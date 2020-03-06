The application and script has been thoroughly tested in Powershell 4 and 5 and on Citrix and RDP/Windows Server.

Operating admin user must have permission to read password hash and encryption key(for encrypting new/operated user's plain-txt temporary pw) files on for example a share. This is used as an extra verification on top of required access for output file location.
I advice you grant access for the same security groups granted app-access and specified in the config file. 
Full audit txt-logging with admin user and date.

Options/settings are customizable in the settings in the CSV config files. Specify access and fallback groups in the config files and restrict access for the config file location to the same groups.

The app enables deletion, disabling, enabling, clearing lockout, setting or reseting account expiration date, forcing reset och setting password.

You can use the logg file to be picked up from any back-end script for further account proccessing. 

App outputs the current status of a searched user, for example when disabled, account expiration date and lock status/time.

Accounts can be unlocked from the app.

For enabling a user you have the options to clear any attribute, for example description, moving the account, enforce a password change and when done exeuting outputing the input data to any ntfs location to be used by a back-end script.

For disabling an account you have the options to move the account, stamping its description and with an optional timestamp, and clearing any attribut. 
It outputs all input data when done, to be used for example my back-end script CreateMailbox, which is versatile.

You get prompted for verification when deleting a user.

You can either generate a random password or enforce a password change.
Account expiration date can be cleared or set.

You can specify allowed account expirate date range in the config files. 

Management of secondary account type(e.g. admin accounts) has a button and somewhat prepared, but needs setting up in the app and back-end script, the same way as the first account type. 
The button is greyed and need to be enabled.


Compile UserAccOpsApp.ps1 into EXE. I use PS2EXE https://gallery.technet.microsoft.com/scriptcenter/PS2EXE-Convert-PowerShell-9e4e07f1 (Run with NoConsole parameter to build a Windows App without the Powershell console.)



