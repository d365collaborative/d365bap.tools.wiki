---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell
schema: 2.0.0
---

# Remove-PpacEnvironmentGroupRbacRoleMember

## SYNOPSIS
Remove an environment group RBAC assignment.

## SYNTAX

```
Remove-PpacEnvironmentGroupRbacRoleMember [-EnvironmentGroupId] <String> [-RoleAssignmentId] <String>
 [-ProgressAction <ActionPreference>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Deletes one Power Platform RBAC assignment from a group through the Power Platform API.

## EXAMPLES

### EXAMPLE 1
```
Remove-PpacEnvironmentGroupRbacRoleMember -EnvironmentGroupId "00000000-0000-0000-0000-000000000000" -RoleAssignmentId "22222222-2222-2222-2222-222222222222"
```

Deletes one group assignment.
It uses -EnvironmentGroupId to select the group.
It uses -RoleAssignmentId to select the assignment.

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

### -RoleAssignmentId
The unique identifier of the assignment to delete.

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Void
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS

[https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell](https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell)

[https://learn.microsoft.com/en-us/power-platform/admin/programmability-authentication-v2?tabs=powershell%2Cpowershell-interactive%2Cpowershell-confidential](https://learn.microsoft.com/en-us/power-platform/admin/programmability-authentication-v2?tabs=powershell%2Cpowershell-interactive%2Cpowershell-confidential)
