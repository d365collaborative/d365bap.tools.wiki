---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell
https://learn.microsoft.com/en-us/power-platform/admin/programmability-authentication-v2?tabs=powershell%2Cpowershell-interactive%2Cpowershell-confidential
schema: 2.0.0
---

# Get-FscmInstalledModel

## SYNOPSIS
Get installed models from a Finance and Operations environment.

## SYNTAX

```
Get-FscmInstalledModel [-EnvironmentId] <String> [[-Name] <String>] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Reads the installed modules action and returns one object per installed model.
Each row carries display, version, module, and publisher details.

## EXAMPLES

### EXAMPLE 1
```
Get-FscmInstalledModel -EnvironmentId "ContosoEnv"
```

Lists every installed model in the environment.
It uses -EnvironmentId to select the "ContosoEnv" environment.

### EXAMPLE 2
```
Get-FscmInstalledModel -EnvironmentId "ContosoEnv" -Name "*Application*"
```

Finds installed models with a wildcard filter.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Name "*Application*" to match many models.

### EXAMPLE 3
```
Get-FscmInstalledModel -EnvironmentId "ContosoEnv" -Name "ApplicationSuite"
```

Finds installed models by module value.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Name "ApplicationSuite" to match the module.

### EXAMPLE 4
```
Get-FscmInstalledModel -EnvironmentId "ContosoEnv" -AsExcelOutput
```

Exports every installed model to an Excel workbook.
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

### -Name
Filter on display, model, or module value.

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

### D365Bap.Tools.FscmInstalledModel[]
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
