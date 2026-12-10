---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version:
schema: 2.0.0
---

# Add-FscmSecurityRoleMember

## SYNOPSIS
Assigns one or more security roles to a member in a Dynamics 365 ERP environment.

## SYNTAX

```
Add-FscmSecurityRoleMember [-EnvironmentId] <String> [-User] <String> [-Role] <String[]>
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Adds a member to security roles in a Dynamics 365 ERP environment.
Invalid names and failed assignments are skipped with a message.

## EXAMPLES

### EXAMPLE 1
```
Add-FscmSecurityRoleMember -EnvironmentId "env-123" -User "alice" -Role "Sales Clerk"
```

Assigns alice to the Sales Clerk security role.
It uses -EnvironmentId to pick the target environment.
It uses -User to match a person by UPN or user id.
It uses -Role to name the security role to assign.

### EXAMPLE 2
```
Add-FscmSecurityRoleMember -EnvironmentId "env-123" -User "alice@contoso.com" -Role "Sales Clerk", "Sales Manager"
```

Assigns one person to two security roles.
It uses -EnvironmentId to pick the target environment.
It uses -User to match a person by UPN or user id.
It uses -Role with several names to assign each one.

## PARAMETERS

### -EnvironmentId
Environment name, GUID (PPAC), or LCS id.
Stops when no environment matches.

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

### -User
UPN or Dynamics 365 ERP user id of the person to assign.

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
One or more security role names.
Each name must exist in the environment.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: True
Position: 3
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

[about_d365bap.tools.Fscm]()
