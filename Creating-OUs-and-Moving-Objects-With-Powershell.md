New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=thomas,DC=local"
Move-ADObject -Identity "CN=thomas,OU=Test OU,DC=thomas,DC=local" -TargetPath "OU=Software Deploy,DC=thomas,DC=local"
Move-ADObject -Identity "CN=WKS01-THOMAS,OU=Test OU,DC=thomas,DC=local" -TargetPath "OU=Software Deploy,DC=thomas,DC=local"
Get-ADOrganizationalUnit -Identity 'OU=Test OU,DC=thomas,DC=local' |
Set-ADObject -ProtectedFromAccidentalDeletion:$false -PassThru |
Remove-ADOrganizationalUnit -Confirm:$false