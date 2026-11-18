---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell
schema: 2.0.0
---

# Get-PpacEnvironmentRbacRoleMember

## SYNOPSIS
List environment RBAC assignments.

## SYNTAX

```
Get-PpacEnvironmentRbacRoleMember [-EnvironmentId] <String> [[-ServicePrincipalId] <String>] [[-Role] <String>]
 [-AsExcelOutput] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Retrieves scoped assignments through the Power Platform API with name resolution.

## EXAMPLES

### EXAMPLE 1
```
Get-PpacEnvironmentRbacRoleMember -EnvironmentId "00000000-0000-0000-0000-000000000000"
```

Lists assignments in the environment.
It uses -EnvironmentId to select the environment.

### EXAMPLE 2
```
Get-PpacEnvironmentRbacRoleMember -EnvironmentId "00000000-0000-0000-0000-000000000000" -Role "*admin*"
```

Lists assignments that match the filter.
It uses -EnvironmentId to select the environment.
It uses -Role "*admin*" to filter by definition name or id.

### EXAMPLE 3
```
Get-PpacEnvironmentRbacRoleMember -EnvironmentId "00000000-0000-0000-0000-000000000000" -AsExcelOutput
```

Exports assignments to an Excel workbook.
It uses -EnvironmentId to select the environment.
It uses -AsExcelOutput to write an Excel file.

## PARAMETERS

### -EnvironmentId
Target environment identifier.

```yaml
Type: String
Parameter Sets: (All)
Aliases: PpacEnvId

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ServicePrincipalId
Member object id filter.
Wildcards are accepted.

Default: *

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: *
Accept pipeline input: False
Accept wildcard characters: True
```

### -Role
Assignment definition name, id, or wildcard filter.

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
Exports the results to an Excel workbook.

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

### D365Bap.Tools.PpacRbacRoleAssignment[]
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS

[https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell](https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell)

[https://learn.microsoft.com/en-us/power-platform/admin/programmability-authentication-v2?tabs=powershell%2Cpowershell-interactive%2Cpowershell-confidential](https://learn.microsoft.com/en-us/power-platform/admin/programmability-authentication-v2?tabs=powershell%2Cpowershell-interactive%2Cpowershell-confidential)
