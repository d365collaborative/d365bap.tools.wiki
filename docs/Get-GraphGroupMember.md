---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell
https://learn.microsoft.com/en-us/power-platform/admin/programmability-authentication-v2?tabs=powershell%2Cpowershell-interactive%2Cpowershell-confidential
schema: 2.0.0
---

# Get-GraphGroupMember

## SYNOPSIS
Get members of a Security Group from Azure AD / Entra ID.

## SYNTAX

```
Get-GraphGroupMember [-Group] <String> [-AsExcelOutput] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
Retrieves the members from Azure AD / Entra ID.
An object ID is matched exactly; a display name is matched as a prefix and the first result is used.

## EXAMPLES

### EXAMPLE 1
```
Get-GraphGroupMember -Group "12345678-90ab-cdef-1234-567890abcdef"
```

Retrieves the members of a security group by object ID.
It uses -Group with the object ID of the security group.

### EXAMPLE 2
```
Get-GraphGroupMember -Group "FO-PPE-ENV-ADMINS"
```

Retrieves the members of a security group by display name.
It uses -Group with the display name of the security group.
It will take the first match returned by the Graph API.

## PARAMETERS

### -Group
The ObjectId of the Security Group in Azure AD / Entra ID.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -AsExcelOutput
Exports the member list to an Excel file.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Management.Automation.PSObject[]
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
