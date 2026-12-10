---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# Get-PpeLinkDataLakeTable

## SYNOPSIS
Get the lake-side rows behind Link data configurations.

## SYNTAX

```
Get-PpeLinkDataLakeTable [-EnvironmentId] <String> [[-Name] <String>] [[-LakeName] <String>]
 [[-Include] <String[]>] [-IncludeManaged] [-AsExcelOutput] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
Shows configured tables, generated metadata shortcuts, and history.
Fabric rows carry shortcut state and data lake rows carry sync state.

## EXAMPLES

### EXAMPLE 1
```
Get-PpeLinkDataLakeTable -EnvironmentId "ContosoEnv"
```

Lists the lake rows for configured tables.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It adds no extra rows when -Include is omitted.

### EXAMPLE 2
```
Get-PpeLinkDataLakeTable -EnvironmentId "ContosoEnv" -Include Metadata, History
```

Adds generated metadata shortcuts and history rows.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Include to add the Metadata and History rows.

### EXAMPLE 3
```
Get-PpeLinkDataLakeTable -EnvironmentId "ContosoEnv" -IncludeManaged
```

Includes rows from managed profiles that Maker hides.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -IncludeManaged to add the hidden profiles.
It adds no extra rows when -Include is omitted.

### EXAMPLE 4
```
Get-PpeLinkDataLakeTable -EnvironmentId "ContosoEnv" -AsExcelOutput
```

Exports the lake rows to an Excel workbook.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -AsExcelOutput to write the rows to a workbook.
It adds no extra rows when -Include is omitted.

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
Filter on table or display label.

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

### -LakeName
Filter on lake folder name or unique name.

Default: *

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: *
Accept pipeline input: False
Accept wildcard characters: True
```

### -Include
Adds rows to the configured set.

Values: Metadata, History.

Default: None

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: @()
Accept pipeline input: False
Accept wildcard characters: False
```

### -IncludeManaged
Includes profiles that Maker hides as managed.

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

### -AsExcelOutput
Exports the retrieved lake rows to an Excel workbook.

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

### D365Bap.Tools.PpeLinkDataLakeTable[]
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
