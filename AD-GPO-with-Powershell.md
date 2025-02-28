# Description
Use the following Powershell commands for AD GPO's

## Commands
### Create New OU
>     New-ADOrganizationalUnit -Name 'OU_NAME_HERE' -ProtectedFromAccidentalDeletion $FALSE

### Move Object to Different OU
>     Move-ADobject 'CN=OBJECT_NAME,OU=OU_NAME,DC=DOMAIN_NAME,DC=local' -TargetPath 'OU=NEW_OU,DC=DOMAIN_NAME,DC=local'

### Remove OU
>     Remove-ADOrganizationalUnit -Identity "OU=OU_NAME,DC=DOMAIN_NAME,DC=local" -Recursive -Confirm:$false

### Search Eventlogs
>     Get-EventLog -LogName System -InstanceID [EVENT_ID_NUM]