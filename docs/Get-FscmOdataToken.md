---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell
https://learn.microsoft.com/en-us/power-platform/admin/programmability-authentication-v2?tabs=powershell%2Cpowershell-interactive%2Cpowershell-confidential
schema: 2.0.0
---

# Get-FscmOdataToken

## SYNOPSIS
Get an OData access token for a Finance and Operations environment.

## SYNTAX

### Default (Default)
```
Get-FscmOdataToken -EnvironmentId <String> [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### Object
```
Get-FscmOdataToken -EnvironmentId <String> [-AsObject] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

### BearerToken
```
Get-FscmOdataToken -EnvironmentId <String> [-AsBearerToken] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
Reads cached credentials and returns a token for the environment resource.
Handle the output as plain text.

## EXAMPLES

### EXAMPLE 1
```
Get-FscmOdataToken -EnvironmentId "ContosoEnv"
```

Returns the raw token for the environment.
It uses -EnvironmentId to select the "ContosoEnv" environment.

### EXAMPLE 2
```
Get-FscmOdataToken -EnvironmentId "ContosoEnv" -AsBearerToken
```

Returns the bearer token for header use.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -AsBearerToken to add the bearer prefix.

### EXAMPLE 3
```
Get-FscmOdataToken -EnvironmentId "ContosoEnv" -AsObject
```

Returns the token as a typed object.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -AsObject to request the typed object.

## PARAMETERS

### -EnvironmentId
Environment name, environment GUID (PPAC), or LCS environment ID.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -AsBearerToken
Returns the token with a bearer prefix for header use.

```yaml
Type: SwitchParameter
Parameter Sets: BearerToken
Aliases:

Required: True
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -AsObject
Returns a typed object with token details.

```yaml
Type: SwitchParameter
Parameter Sets: Object
Aliases:

Required: True
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.String
### System.String
### D365Bap.Tools.FscmOdataToken
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
