Script is customizable by settings in the CSV config files.

Operating admin user must have permission to read password hash and encryption key(for removing operated user plaint-txt pw) files for example share location. I advice you grant access for the same built-in access groups as specified in the config-file.


Management of secondary account type(e.g. admin accounts) is not enabled. Set it up in the app and back-end script, the same way as the first account type.

Compile UserAccOpsApp.ps1 into EXE. I use PS2EXE https://gallery.technet.microsoft.com/scriptcenter/PS2EXE-Convert-PowerShell-9e4e07f1 (Run with NoConsole parameter to build a Windows App without the Powershell console.)

Both the appplication and the back-end script needs modify permission to the folder where you point the input files.

The application and script is tested on Powershell 4 and 5.
