---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version:
schema: 2.0.0
---

# Add-FscmUserFromSecurityGroup

## SYNOPSIS
Creates users from an Entra group and assigns them a security role.

## SYNTAX

```
Add-FscmUserFromSecurityGroup [-EnvironmentId] <String> [-SecurityGroup] <String> [[-Role] <String>]
 [-RemapExisting] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Creates users in the selected Dynamics 365 ERP environment from the members of an Entra group, then grants them access.

The environment lookup stops with an error when no environment matches.

## EXAMPLES

### EXAMPLE 1
```
Add-FscmUserFromSecurityGroup -EnvironmentId "env-123" -SecurityGroup "Contoso Sales Team" -Role "Sales Clerk"
```

It creates users from the group members.
It uses -EnvironmentId to select the environment.
It uses -SecurityGroup to select the Entra group.
It uses -Role to assign the "Sales Clerk" role.
It skips remapping because -RemapExisting is not set.

### EXAMPLE 2
```
Add-FscmUserFromSecurityGroup -EnvironmentId "env-123" -SecurityGroup "Contoso Sales Team" -Role "Sales Clerk" -RemapExisting
```

It creates users from the group members.
It uses -EnvironmentId to select the environment.
It uses -SecurityGroup to select the Entra group.
It uses -Role to assign the "Sales Clerk" role.
It remaps an existing user when -RemapExisting is set.

## PARAMETERS

### -EnvironmentId
Environment name, GUID (PPAC id), or LCS environment id.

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

### -SecurityGroup
Name or id of the Entra group to read members from.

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
Name or id of the security role to assign.

Default: System user

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: System user
Accept pipeline input: False
Accept wildcard characters: False
```

### -RemapExisting
Remap an existing user with the same UserId to the new UPN.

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

### System.Void
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS

[about_d365bap.tools.Fscm]()
