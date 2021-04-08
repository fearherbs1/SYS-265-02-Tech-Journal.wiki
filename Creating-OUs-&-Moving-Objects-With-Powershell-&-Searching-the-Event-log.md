# Here are some useful AD Powershell Commands:


Create OU: 
Here we are creating the OU "Software Deploy"  

`New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=thomas,DC=local"`

Move User:  
Here we are moving the user "thomas"  
`Move-ADObject -Identity "CN=thomas,OU=Test OU,DC=thomas,DC=local" -TargetPath "OU=Software Deploy,DC=thomas,DC=local"`

Move Computer:  
Here we are moving the Computer "WKS01-THOMAS"  
`Move-ADObject -Identity "CN=WKS01-THOMAS,OU=Test OU,DC=thomas,DC=local" -TargetPath "OU=Software Deploy,DC=thomas,DC=local"`

Delete Write Protected OU:  
Here we are deleting the write protected OU "Test OU"  

```
Get-ADOrganizationalUnit -Identity 'OU=Test OU,DC=thomas,DC=local' |
Set-ADObject -ProtectedFromAccidentalDeletion:$false -PassThru |
Remove-ADOrganizationalUnit -Confirm:$false
```

Search the event log for a string:  
here we are searching the system logs for the string "PuTTY"  

`Get-Event-Log -Logname System -Message *putty*`
