---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# Get-PpeDataLakeFolder

## SYNOPSIS
Get data lake folders from a Dataverse environment.

## SYNTAX

```
Get-PpeDataLakeFolder [-EnvironmentId] <String> [[-Name] <String>] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Reads datalakefolders with attached Synapse databases.
Each row shows lake endpoints and database counts.

## EXAMPLES

### EXAMPLE 1
```
Get-PpeDataLakeFolder -EnvironmentId "ContosoEnv"
```

Lists every lake folder in the environment.
It uses -EnvironmentId to select the "ContosoEnv" environment.

### EXAMPLE 2
```
Get-PpeDataLakeFolder -EnvironmentId "ContosoEnv" -Name "cds_*"
```

Finds lake folders with a wildcard filter.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Name "cds_*" to match many folders.

### EXAMPLE 3
```
Get-PpeDataLakeFolder -EnvironmentId "ContosoEnv" -AsExcelOutput
```

Exports every lake folder to an Excel workbook.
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
Filter on folder name or unique name.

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
Exports the retrieved folders to an Excel workbook.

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

### D365Bap.Tools.PpeDataLakeFolder[]
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
