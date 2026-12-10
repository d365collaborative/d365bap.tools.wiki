---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version:
schema: 2.0.0
---

# Add-FscmUser

## SYNOPSIS
Add a user to a Finance and Operations environment and assign a security role.

## SYNTAX

```
Add-FscmUser [-EnvironmentId] <String> [-User] <String> [[-Role] <String>] [-RemapExisting]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Looks up the person in Entra ID, creates or updates the matching account in a Finance and Operations environment, and assigns the requested access.
A failed create, update, or assignment stops the command with a warning.

## EXAMPLES

### EXAMPLE 1
```
Add-FscmUser -EnvironmentId "ContosoEnv" -User "john.doe"
```

Adds john.doe to ContosoEnv with the default role.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -User "john.doe" to identify the person.
It uses the default -Role "System user".
It leaves -RemapExisting off, so an existing account is skipped.

### EXAMPLE 2
```
Add-FscmUser -EnvironmentId "ContosoEnv" -User "john.doe" -Role "Sales tax manager"
```

Adds john.doe to ContosoEnv and assigns the Sales tax manager role.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -User "john.doe" to identify the person.
It uses -Role "Sales tax manager" to pick the security role.
It leaves -RemapExisting off, so an existing account is skipped.

### EXAMPLE 3
```
Add-FscmUser -EnvironmentId "ContosoEnv" -User "john.doe" -RemapExisting
```

Adds john.doe to ContosoEnv and remaps an existing account.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -User "john.doe" to identify the person.
It uses the default -Role "System user".
It uses -RemapExisting to remap the account with the same UserId.

## PARAMETERS

### -EnvironmentId
Environment name, PPAC GUID, or LCS ID.
Stops with an error when no environment matches.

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
The person to add, by user name, user ID, or UPN.
Falls back to UPN when mail is empty.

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
Security role to assign, by name or ID.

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
Remaps an existing account with the same UserId to the new UPN instead of skipping it.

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
