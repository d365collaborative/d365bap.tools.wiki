---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version:
schema: 2.0.0
---

# Set-FscmUserAccess

## SYNOPSIS
Enable or disable user access in a Dynamics 365 Finance & Operations environment

## SYNTAX

```
Set-FscmUserAccess [-EnvironmentId] <String> [-User] <String[]> [-Enabled] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
Updates the access flag for accounts in the SystemUsers OData endpoint of a Dynamics 365 Finance & Operations (FSCM) environment.

Each account is matched by FscmUserId, UPN, alias, email address, or display name.

## EXAMPLES

### EXAMPLE 1
```
Set-FscmUserAccess -EnvironmentId "eec2c631-a3ec-4b02-8ebc-b67f89e77ba0" -User "john.doe@contoso.com" -Enabled
```

Enables the account in the specified environment.
It uses -EnvironmentId eec2c631-a3ec-4b02-8ebc-b67f89e77ba0.
It uses -User john.doe@contoso.com.
It uses -Enabled to grant access.

### EXAMPLE 2
```
Set-FscmUserAccess -EnvironmentId "eec2c631-a3ec-4b02-8ebc-b67f89e77ba0" -User "john.doe@contoso.com"
```

Disables the account in the specified environment.
It uses -EnvironmentId eec2c631-a3ec-4b02-8ebc-b67f89e77ba0.
It uses -User john.doe@contoso.com.
It omits -Enabled, so the account is disabled.

### EXAMPLE 3
```
Set-FscmUserAccess -EnvironmentId "eec2c631-a3ec-4b02-8ebc-b67f89e77ba0" -User "john.doe@contoso.com","jane.doe@contoso.com" -Enabled
```

Enables two accounts in the specified environment.
It uses -EnvironmentId eec2c631-a3ec-4b02-8ebc-b67f89e77ba0.
It uses -User for both accounts.
It uses -Enabled to grant access.

## PARAMETERS

### -EnvironmentId
The id of the environment to update.

Get valid ids from Get-BapEnvironment.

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
One or more users.
Each value matches FscmUserId, UPN, alias, email, or name, in that order.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Enabled
Switch to enable the account.

Omit it (default) to disable the account.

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
