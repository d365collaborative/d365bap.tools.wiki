---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell
https://learn.microsoft.com/en-us/power-platform/admin/programmability-authentication-v2?tabs=powershell%2Cpowershell-interactive%2Cpowershell-confidential
schema: 2.0.0
---

# Get-FscmEnvironmentVersion

## SYNOPSIS
Get version numbers from a Finance and Operations environment.

## SYNTAX

```
Get-FscmEnvironmentVersion [-EnvironmentId] <String> [-AsExcelOutput] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
Reads version actions and returns one object with application and platform details.
Each row carries build identifiers.

## EXAMPLES

### EXAMPLE 1
```
Get-FscmEnvironmentVersion -EnvironmentId "ContosoEnv"
```

Lists version details for the environment.
It uses -EnvironmentId to select the "ContosoEnv" environment.

### EXAMPLE 2
```
Get-FscmEnvironmentVersion -EnvironmentId "ContosoEnv" -AsExcelOutput
```

Exports version details to an Excel workbook.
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

### -AsExcelOutput
Exports the retrieved version details to an Excel workbook.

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

### D365Bap.Tools.FscmEnvironmentVersion[]
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
