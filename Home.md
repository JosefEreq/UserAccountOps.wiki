The application and script has been tested in Powershell 4 and 5 on Citrix/RDP, Windows Server 2012 R2/2016.

Operating admin user must have permission to read password hash and encryption key files, on for example a share. They are used for encrypting operated user's temporary password. 
I advice you grant credential/key-access for the same security group as app-access granted group specified in the config file. This serves as extra security on top of required access on output file share/location.

Audit logging is built in the back-end script, including admin user and timestamp.

The scope of users to administer is defined by Organizational Unit, and specified in AppADSettings.csv.

Options/settings are customizable in the CSV config files. Specify access and fallback groups in the config files and restrict access for the config file location to the same groups.

The app enables deletion, disabling, enabling, clearing lockout, setting or reseting account expiration date and setting or forcing reset of password.

In the config file you have the option to generate a output file for each operation executed by the back-end script, for further account proccessing by another back-end script. All input date are present in the output file.

App displays the current status of an searched user, for example when disabled, account expiration date and lock status/time. 

To display timestamp of disabled users you need to add a timestamp on users description field when you disable them. Specify your applied format for the description field in the config files. 
The back-end script sets the user description with a timestamp and optional text, if enabled in the config file. (There's also the option "InactiveStamp" in the config file, which can be set with a text/date format in case you disable users for inactivity and timestamp their description field.)

For enabling an account you can configure the options to clear any attribute, for example description, moving the account and each admin can choose to enforce a password change when enabling a user.

For disabling an account you can configure the options to move the account, stamping its description and with an optional timestamp, and clearing any attribut. 

You get prompted for verification when deleting an account.

You can generate a random password or enforce a password change on accounts.

Account expiration date can be cleared or set.
You can configure maximum allowed account expirate date in the config files. 

Management of secondary account type(e.g. admin accounts) has a greyed out button and is somewhat prepared, but needs setting up in the app and back-end script, the same way as the first account type. 


Compile UserAccOpsApp.ps1 into EXE. I use PS2EXE https://gallery.technet.microsoft.com/scriptcenter/PS2EXE-Convert-PowerShell-9e4e07f1 (Run with NoConsole parameter to build a Windows App without the Powershell console.)



