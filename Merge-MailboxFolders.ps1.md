# Summary

A PowerShell script that uses EWS (requires the EWS Managed API) to merge folders within a mailbox.  It can be used for multiple folders, and automated against multiple mailboxes.  The script handles throttling and so works against large Office 365 mailboxes.

## Parameters

`-SourceMailbox`: Specifies the source mailbox (from which items will be moved/copied).

`-TargetMailbox`: Specifies the target mailbox (if not specified, the source mailbox is also the target).

`-SourcePublicFolders`: Set this switch to access public folders instead of the user's primary mailbox as the data source.

`-TargetPublicFolders`: Set this switch to move items to public folders.

`-MergeFolderList`: Specifies the folder(s) to be merged. e.g. `@{"WellKnownFolderName.Inbox" = "WellKnownFolderName.Inbox"}`.

`-ExcludeFolderList`: Specifies the folder(s) to be excluded.  Any folders that match the display name(s) will be ignored.

`-PathsRelativeToMailboxRoot`: If set, the folder paths are relative to the mailbox root.  If this switch is not present, folder paths are assumed to be relative to message folder root (i.e. Top of Information Store).

`-ExcludedMessageClasses`: A list of message classes to be excluded from processing.  Any items of these classes will be ignored.

`-IncludedMessageClasses`: A list of message classes to be processed.  Any that don't match will be ignored.

`-SearchFilter`: If specified, only items that match the given AQS filter will be moved (see [https://msdn.microsoft.com/EN-US/library/dn579420(v=exchg.150).aspx](https://msdn.microsoft.com/EN-US/library/dn579420(v=exchg.150).aspx)).

`-OnlyItemsCreatedBefore`: If specified, only items that were created before the specified date will be processed (useful for archiving).

`-OnlyItemsSentReceivedBefore`: If specified, only items that were sent of received before the specified date will be processed (useful for archiving).

`-OnlyItemsCreatedAfter`: If specified, only items that were created before the specified date will be processed (useful for archiving).

`-OnlyItemsSentReceivedAfter`: If specified, only items that were sent of received before the specified date will be processed (useful for archiving).

`-ByFolderId`: When specified, the folders in MergeFolderList are identified by EwsId (not path).

`-ByEntryId`: When specified, the folders in MergeFolderList are identified by EntryId (not path).

`-ProcessSubfolders`: When specified, subfolders will also be processed.

`-CombineSubfolders`: When specified, all items in subfolders of source will be moved to specified target folder (hierarchy will NOT be maintained).

`-CreateTargetFolder`: When specified, if the target folder doesn't exist, then it will be created (if possible).

`-SourceArchive`: When specified, the source mailbox being accessed will be the archive mailbox.

`-TargetArchive`: When specified, the target mailbox being accessed will be the archive mailbox.

`-AssociatedItems`: When specified, hidden (associated) items of the folder are processed (normal items are ignored).

`-Delete`: When specified, the source folder will be deleted after the move (can't be used with -Copy).

`-Copy`: When specified, items are copied rather than moved (can't be used with -Delete).

`-WhatIf`: If set, no changes will be made to the target mailbox (but actions that would be taken will be logged).

`-Credential`: Credentials used to authenticate with EWS (provided as `PSCredential`).

