This is a collection of PowerShell scripts that can perform a variety of mailbox related tasks using Exchange Web Services.  EWS is available in both Exchange Online and on-premises.  Most scripts will work in either environment.

Basic tasks can be achieved more easily using Graph (take a look at the [Microsoft Graph PowerShell SDK](https://docs.microsoft.com/en-us/graph/powershell/installation)).  These scripts were originally developed when EWS was the recommended mailbox API.

The scripts in the Legacy folder are self-contained.  They will receive minimal updates.  Any future updates will be made to a new framework to minimise repeating code (maintaining the legacy scripts is time consuming as they do not currently share code).  This will be published here as soon as it is ready.  In the meantime, I am moving scripts that were previously published on Technet to this repository and also updating the documentation.

**All scripts are provided as samples only.**  It is up to the user to validate that they work, and to take any necessary precautions before running (e.g. backing up a mailbox).  Some of the scripts are potentially highly destructive (depending upon the parameters passed in).


### [Merge-MailboxFolders.ps1](https://github.com/David-Barrett-MS/PowerShell-EWS-Scripts/wiki/Merge-MailboxFolders.ps1)
This script can be used to bulk move/copy items between folders.  It can also be used to move items to and from the archive mailbox, and in some cases between mailboxes (this depends on access permissions and also the locations of the mailboxes - it can't transfer between tenants, for example).