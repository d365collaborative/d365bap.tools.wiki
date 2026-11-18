---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell
schema: 2.0.0
---

# Get-PpacEnvironmentGroupRbacRoleMember

## SYNOPSIS
List environment group RBAC assignments.

## SYNTAX

```
Get-PpacEnvironmentGroupRbacRoleMember [-EnvironmentGroupId] <String> [[-ServicePrincipalId] <String>]
 [[-Role] <String>] [-AsExcelOutput] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Returns Power Platform RBAC assignments that apply inside one group scope.

## EXAMPLES

### EXAMPLE 1
```
Get-PpacEnvironmentGroupRbacRoleMember -EnvironmentGroupId "00000000-0000-0000-0000-000000000000"
```

Lists group assignments.
It uses -EnvironmentGroupId to select the group.

### EXAMPLE 2
```
Get-PpacEnvironmentGroupRbacRoleMember -EnvironmentGroupId "00000000-0000-0000-0000-000000000000" -Role "*admin*"
```

Lists filtered group assignments.
It uses -EnvironmentGroupId to select the group.
It uses -Role to filter assignments.

### EXAMPLE 3
```
Get-PpacEnvironmentGroupRbacRoleMember -EnvironmentGroupId "00000000-0000-0000-0000-000000000000" -AsExcelOutput
```

Exports group assignments.
It uses -EnvironmentGroupId to select the group.
It uses -AsExcelOutput to write an Excel file.

## PARAMETERS

### -EnvironmentGroupId
The unique identifier of the environment group.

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

### -ServicePrincipalId
Service principal filter.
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
Assignment name, id, or wildcard filter.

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
Instructs the cmdlet to output the results as an Excel file.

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
### System.Object[]
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS

[https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell](https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell)

[https://learn.microsoft.com/en-us/power-platform/admin/programmability-authentication-v2?tabs=powershell%2Cpowershell-interactive%2Cpowershell-confidential](https://learn.microsoft.com/en-us/power-platform/admin/programmability-authentication-v2?tabs=powershell%2Cpowershell-interactive%2Cpowershell-confidential)
