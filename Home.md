The application and script has been tested in Powershell 4 and 5 on Windows Server 2012 R2/2016.

Specify the names of access and fallback groups and service account for the app/back-end script in AppADSettings.csv.
Operating admin users must have read NTFS-permission on hashed service account password and encryption key files.
Restrict the AD permission for the service account to only the app operations.
The other hashed key is for encrypting operated users temporary password.

Grant credential/key-access for the same security group as admin access granted group specified in the config file. 

The scope of users to administer is defined by Organizational Unit, and specified in AppADSettings.csv.

There are many other options/settings config files. and restrict NTFS read access for the config files and write/modify access for output file locations to the same groups.

There's a authorization-function inside the app, which is just a visible way to show the admin user if they are missing access group membership. The above mentioned NTFS-permission for the output location is how you actually secure authorized usage.

The app enable admins to delete, disable, enable, clear lockout, set or reset account expiration date and set or force reset of password.

In config file AppADSettings.csv you have the option to generate a output file for each operation executed by the back-end script, for further account proccessing by another back-end script. All input date are present in the 2nd output file.

App displays the current status of an searched user, for example when disabled, account expiration date and lock status/time. 

To display timestamp of disabled users you need to add a timestamp on users description field when you disable them. 
The back-end script sets the users description with a timestamp and optional text when disabling them, if enabled in the config file. (There's also the option "InactiveStamp" in the config file, in case you disable users for inactivity and timestamp their description field in another format/text.)

For enabling an account you can configure the options to clear any attribute, for example description and moving the account, and each admin can choose to enforce a password change when enabling a user.

For disabling an account you can configure the options to move the account, adding text to the description with an optional timestamp and clearing any attribut. 

Admins get prompted for verification when deleting an account.

Admins can generate a random password or enforce a password change on accounts.

Admins can set or clear account expiration date.
You can configure maximum allowed account expirate date in the config files. 

Management of secondary account type(e.g. admin accounts) has a greyed out button and is somewhat prepared, but needs setting up in the app and back-end script, the same way as the first account type. 

There's no real audit logging in the app/back-end script.

Compile UserAccOpsApp.ps1 into EXE. I use PS2EXE https://gallery.technet.microsoft.com/scriptcenter/PS2EXE-Convert-PowerShell-9e4e07f1 (Run with NoConsole parameter to build a Windows App without the Powershell console.)



