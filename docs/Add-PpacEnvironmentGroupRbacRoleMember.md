---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell
schema: 2.0.0
---

# Add-PpacEnvironmentGroupRbacRoleMember

## SYNOPSIS
Add an environment group RBAC member.

## SYNTAX

```
Add-PpacEnvironmentGroupRbacRoleMember [-EnvironmentGroupId] <String> [-ServicePrincipalId] <String>
 [-Role] <String> [-Scope] <String> [[-PrincipalType] <String>] [-ProgressAction <ActionPreference>] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Creates a Power Platform RBAC assignment inside one group and returns the new membership.

## EXAMPLES

### EXAMPLE 1
```
Add-PpacEnvironmentGroupRbacRoleMember -EnvironmentGroupId "00000000-0000-0000-0000-000000000000" -ServicePrincipalId "11111111-1111-1111-1111-111111111111" -Role "Power Platform Administrator" -Scope "/tenants/22222222-2222-2222-2222-222222222222/environmentGroups/00000000-0000-0000-0000-000000000000"
```

Assigns a member to the group.
It uses -EnvironmentGroupId to select the group.
It uses -ServicePrincipalId to select the member.
It uses -Role to select the assignment.
It uses -Scope to set the evaluation location.
It uses the default -PrincipalType ApplicationUser.

### EXAMPLE 2
```
Add-PpacEnvironmentGroupRbacRoleMember -EnvironmentGroupId "00000000-0000-0000-0000-000000000000" -ServicePrincipalId "11111111-1111-1111-1111-111111111111" -Role "Power Platform Administrator" -Scope "/tenants/22222222-2222-2222-2222-222222222222/environmentGroups/00000000-0000-0000-0000-000000000000" -PrincipalType "ApplicationUser"
```

Assigns a member with an explicit kind.
It uses -EnvironmentGroupId to select the group.
It uses -ServicePrincipalId to select the member.
It uses -Role to select the assignment.
It uses -Scope to set the evaluation location.
It uses -PrincipalType to set the principal kind.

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
The object id of the service principal for the new member.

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

### -Role
The RBAC name or id for the new assignment.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Scope
The evaluation location for the new assignment.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PrincipalType
The principal kind for the new member.

Default: ApplicationUser

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: ApplicationUser
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### D365Bap.Tools.PpacRbacRoleAssignment
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS

[https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell](https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell)

[https://learn.microsoft.com/en-us/power-platform/admin/programmability-authentication-v2?tabs=powershell%2Cpowershell-interactive%2Cpowershell-confidential](https://learn.microsoft.com/en-us/power-platform/admin/programmability-authentication-v2?tabs=powershell%2Cpowershell-interactive%2Cpowershell-confidential)
