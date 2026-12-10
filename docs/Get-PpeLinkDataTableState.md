---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# Get-PpeLinkDataTableState

## SYNOPSIS
Get the raw sync state rows for Link data tables.

## SYNTAX

```
Get-PpeLinkDataTableState [-EnvironmentId] <String> [[-Name] <String>] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Returns every table state row, including older rows that the table cmdlet collapses to the newest.

## EXAMPLES

### EXAMPLE 1
```
Get-PpeLinkDataTableState -EnvironmentId "ContosoEnv"
```

Lists sync state for every linked table.
It uses -EnvironmentId to select the "ContosoEnv" environment.

### EXAMPLE 2
```
Get-PpeLinkDataTableState -EnvironmentId "ContosoEnv" -Name "systemuser"
```

Finds sync state for one linked table.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Name "systemuser" to match one table.

### EXAMPLE 3
```
Get-PpeLinkDataTableState -EnvironmentId "ContosoEnv" -AsExcelOutput
```

Exports every table state to an Excel workbook.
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
Filter on entity or state record name.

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
Exports the retrieved table states to an Excel workbook.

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

### D365Bap.Tools.PpeLinkDataTableState[]
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
