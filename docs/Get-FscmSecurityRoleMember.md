---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell
https://learn.microsoft.com/en-us/power-platform/admin/programmability-authentication-v2?tabs=powershell%2Cpowershell-interactive%2Cpowershell-confidential
schema: 2.0.0
---

# Get-FscmSecurityRoleMember

## SYNOPSIS
Get security role members from a Finance and Operations environment.

## SYNTAX

```
Get-FscmSecurityRoleMember [-EnvironmentId] <String> [-Role] <String> [[-User] <String>] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Reads membership endpoints and returns one object per assignment.
Each row carries identifiers and contact details.

## EXAMPLES

### EXAMPLE 1
```
Get-FscmSecurityRoleMember -EnvironmentId "ContosoEnv" -Role "System Administrator"
```

Lists members of one role.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Role "System Administrator" to pick the role.

### EXAMPLE 2
```
Get-FscmSecurityRoleMember -EnvironmentId "ContosoEnv" -Role "-SYSADMIN-" -User "*john*"
```

Finds members with a wildcard filter.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Role "-SYSADMIN-" to pick the role.
It uses -User "*john*" to match many users.

### EXAMPLE 3
```
Get-FscmSecurityRoleMember -EnvironmentId "ContosoEnv" -Role "System Administrator" -AsExcelOutput
```

Exports members of one role to a workbook.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Role "System Administrator" to pick the role.
It uses -AsExcelOutput to write the rows to a workbook.

## PARAMETERS

### -EnvironmentId
Environment name, environment GUID (PPAC), or LCS environment ID.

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

### -Role
Role identifier or role value to select members from.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -User
Filter on user identifier or user value.

Default: *

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: *
Accept pipeline input: False
Accept wildcard characters: True
```

### -AsExcelOutput
Exports the retrieved metadata to an Excel workbook.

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

### D365Bap.Tools.FscmUser[]
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
