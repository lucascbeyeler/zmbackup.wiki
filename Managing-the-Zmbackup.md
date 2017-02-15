# Zmbackup Structure

Zmbackup structure is maintaned only by three files: zmbackup itself, zmbackup.conf, and sessions.txt. Below there is a explanation for each one of the files and what it does in your environment.

## zmbackup

The first one is the zmbackup script itself, where you going to open only when you need to make some modifications by your own. The script is stored inside /usr/local/bin and only the zimbra user can execute it. This is made as a design choice: the zimbra user is the only one that has the .bashrc with the correctly $PATH configured, and is easy to maintain and give support if I only load the this file. Synacor change from time to time the path for the zimbra and ldap binary.

When you execute zmbackup, you have three choices of backup: full, incremental, and distribution list. Each one of the options have a different behavior.

### Full Backup

The first one is the Full Backup, where it does a backup of everything the user access and store in the Web Client with the exception of Spam and Trash: both of this folders are not covered by zmbackup as a strategy to make the script more quickly. You can still make the backup of this folders, but you will need to change the following options in each Class of Service or account you want this backup:

    zmprov mc <COS> zimbraPrefIncludeTrashInSearch TRUE
    zmprov mc <COS> zimbraPrefIncludeSpamInSearch TRUE

When you execute any kind of backup, the first thing zmbackup will do is search if exist a backup in that day for the account. If exist, the zmbackup will not execute again and will only return for you the information that there is a valid backup already done in the day for that account. If no backup was done for the account, then the zmbackup will export all the LDAP entry for each account you choose to do, or all the accounts if the field wasn't specified. Only after this the zmbackup will start the backup of all the mail accounts and store each one of them inside a temporary folder, that in the end will be renamed to "full-YYYYmmddHHMMSS".

The backup process will be executed using GNU parallel, a software that execute various scripts or commands at the same time. The benefit compared to "&" is that parallel manage when a process end and when a new one should be started. At the end of the process, a e-mail containing the result of the process is sended to the admin account, or the account you configured in EMAIL_NOTIFY.