---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version:
schema: 2.0.0
---

# Add-FscmEntraApplication

## SYNOPSIS
Add a registered Entra (AAD) application to a Finance and Operations environment.

## SYNTAX

```
Add-FscmEntraApplication [-EnvironmentId] <String> [-ClientId] <String> [[-Name] <String>]
 [-MappedUser] <String> [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Registers an Entra (Azure AD) application in a Finance and Operations environment by creating a SysAADClients record.
It validates the user and checks for duplicates, warns if registration fails, and returns the app.

## EXAMPLES

### EXAMPLE 1
```
Add-FscmEntraApplication -EnvironmentId "ContosoEnv" -ClientId "00000000-0000-0000-0000-000000000001" -MappedUser "svc-integration"
```

Registers a service account application in ContosoEnv.
It uses -EnvironmentId "ContosoEnv".
It uses -ClientId "00000000-0000-0000-0000-000000000001".
It uses -MappedUser "svc-integration".
It uses the default -Name, the client ID.

### EXAMPLE 2
```
Add-FscmEntraApplication -EnvironmentId "ContosoEnv" -ClientId "00000000-0000-0000-0000-000000000001" -MappedUser "svc-integration@contoso.com"
```

Registers the application for a user with a UPN.
It uses -EnvironmentId "ContosoEnv".
It uses -ClientId "00000000-0000-0000-0000-000000000001".
It uses -MappedUser "svc-integration@contoso.com".
It uses the default -Name, the client ID.

### EXAMPLE 3
```
Add-FscmEntraApplication -EnvironmentId "ContosoEnv" -ClientId "00000000-0000-0000-0000-000000000001" -Name "Contoso Integration App" -MappedUser "svc-integration"
```

Registers the application with a display name.
It uses -EnvironmentId "ContosoEnv".
It uses -ClientId "00000000-0000-0000-0000-000000000001".
It uses -Name "Contoso Integration App".
It uses -MappedUser "svc-integration".

## PARAMETERS

### -EnvironmentId
Environment to register in: name, PPAC GUID or LCS ID.
Stops with an error if none matches.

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

### -ClientId
The Entra application (client) ID to register.
It must not already exist in the environment.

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

### -Name
Display name of the registered application.
Defaults to the client ID when omitted.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -MappedUser
Finance and Operations user to map to: user name, user ID or UPN.
Must exist.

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### D365Bap.Tools.FscmEntraApplication
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS

[about_d365bap.tools.Fscm]()
