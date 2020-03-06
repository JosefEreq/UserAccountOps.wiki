The application and script has been thoroughly tested in Powershell 4 and 5 on Citrix/RDP, Windows Server 2012 R2/2016.

Operating admin user must have permission to read password hash and encryption key(for encrypting new/operated user's plain-txt temporary pw) files on for example a share. This is used as an extra verification on top of required access for output file share/location.
I advice you grant access for the same security groups granted app-access and specified in the config file. 
Full audit txt-logging with admin user and date.

Options/settings are customizable in the settings in the CSV config files. Specify access and fallback groups in the config files and restrict access for the config file location to the same groups.

The scope of user administration is defined by Organizational Unit, and specified in the config file.

The app enables deletion, disabling, enabling, clearing lockout, setting or reseting account expiration date, forcing reset och setting password.

In the config file you have the option to generate a output file for each operation executed by the back-end script, for further account proccessing by another back-end script. All input date are present in the output file.

App displays the current status of an searched user, for example when disabled, account expiration date and lock status/time.

Accounts can be unlocked from the app.

For enabling a user you have the options to clear any attribute, for example description, moving the account and each admin can choose to enforce a password change when enabling a user.

For disabling an account you have the options to move the account, stamping its description and with an optional timestamp, and clearing any attribut. 

You get prompted for verification when deleting a user.

You can either generate a random password or enforce a password change.
Account expiration date can be cleared or set.

You can specify allowed account expirate date range in the config files. 

Management of secondary account type(e.g. admin accounts) has a greyed out button and somewhat prepared, but needs setting up in the app and back-end script, the same way as the first account type. 


Compile UserAccOpsApp.ps1 into EXE. I use PS2EXE https://gallery.technet.microsoft.com/scriptcenter/PS2EXE-Convert-PowerShell-9e4e07f1 (Run with NoConsole parameter to build a Windows App without the Powershell console.)



