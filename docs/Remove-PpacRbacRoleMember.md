---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/rest/api/power-platform/authorization/role-based-access-control/delete-role-assignment
schema: 2.0.0
---

# Remove-PpacRbacRoleMember

## SYNOPSIS
Remove a PPAC RBAC role assignment from the tenant.

## SYNTAX

```
Remove-PpacRbacRoleMember [-RoleAssignmentId] <String> [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
Deletes a PPAC RBAC role assignment in the tenant.
This revokes permissions previously granted to a service principal in Power Platform.

## EXAMPLES

### EXAMPLE 1
```
Remove-PpacRbacRoleMember -RoleAssignmentId "00000000-0000-0000-0000-000000000000"
```

Removes the role assignment.
It uses -RoleAssignmentId to select the assignment.

## PARAMETERS

### -RoleAssignmentId
The id of the role assignment to remove.
Use Get-PpacRbacRoleMember to find it.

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Void
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS

[https://learn.microsoft.com/en-us/rest/api/power-platform/authorization/role-based-access-control/delete-role-assignment](https://learn.microsoft.com/en-us/rest/api/power-platform/authorization/role-based-access-control/delete-role-assignment)
