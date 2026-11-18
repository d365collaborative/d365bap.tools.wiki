---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell
https://learn.microsoft.com/en-us/power-platform/admin/programmability-authentication-v2?tabs=powershell%2Cpowershell-interactive%2Cpowershell-confidential
schema: 2.0.0
---

# Get-FscmEntraApplication

## SYNOPSIS
Get Entra registered applications from a Finance and Operations environment.

## SYNTAX

```
Get-FscmEntraApplication [-EnvironmentId] <String> [[-ClientId] <String>] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Reads the SysAADClients entity and returns one object per registered app.
Each row carries identifiers for lookup.

## EXAMPLES

### EXAMPLE 1
```
Get-FscmEntraApplication -EnvironmentId "ContosoEnv"
```

Lists every registered app in the environment.
It uses -EnvironmentId to select the "ContosoEnv" environment.

### EXAMPLE 2
```
Get-FscmEntraApplication -EnvironmentId "ContosoEnv" -ClientId "Admin"
```

Finds apps by user value.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -ClientId "Admin" to match the user.

### EXAMPLE 3
```
Get-FscmEntraApplication -EnvironmentId "ContosoEnv" -ClientId "*Integration*"
```

Finds apps with a wildcard filter.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -ClientId "*Integration*" to match many apps.

### EXAMPLE 4
```
Get-FscmEntraApplication -EnvironmentId "ContosoEnv" -AsExcelOutput
```

Exports every registered app to an Excel workbook.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -AsExcelOutput to write the rows to a workbook.

## PARAMETERS

### -EnvironmentId
Environment name, environment GUID (PPAC), or LCS environment ID.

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
Filter on client, app, or user value.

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

### -AsExcelOutput
Exports the retrieved metadata to an Excel workbook.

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

### D365Bap.Tools.FscmEntraApplication[]
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
