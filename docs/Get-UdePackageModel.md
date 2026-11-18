---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# Get-UdePackageModel

## SYNOPSIS
Gets local UDE package models

## SYNTAX

```
Get-UdePackageModel [[-Version] <String>] [[-Model] <String[]>] [-DependencyOrdered] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Lists entries from local package folders with their descriptor references.

## EXAMPLES

### EXAMPLE 1
```
Get-UdePackageModel
```

Lists entries from the highest local release.
It uses the default -Version highest match for selection.
It uses the default -Model '*' for all entries.

### EXAMPLE 2
```
Get-UdePackageModel -Version '10.0.2527.250'
```

Lists entries from a specific local release.
It uses -Version '10.0.2527.250' for release selection.
It uses the default -Model '*' for all entries.

### EXAMPLE 3
```
Get-UdePackageModel -Model 'Foundation'
```

Lists a single entry from the highest local release.
It uses the default -Version highest match for selection.
It uses -Model 'Foundation' for entry selection.

### EXAMPLE 4
```
Get-UdePackageModel -DependencyOrdered
```

Lists entries sorted by reliance levels.
It uses -DependencyOrdered for DepLevel ordering.
It uses the default -Version highest match for selection.
It uses the default -Model '*' for all entries.

### EXAMPLE 5
```
Get-UdePackageModel -AsExcelOutput
```

Lists entries into an Excel workbook.
It uses -AsExcelOutput for workbook output.
It uses the default -Version highest match for selection.
It uses the default -Model '*' for all entries.

## PARAMETERS

### -Version
Exact release name.
Label form allowed.
Highest known release when omitted.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Model
Model inside a package.
Supports wildcards.
Allows multiple.

Default: '*'.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: *
Accept pipeline input: False
Accept wildcard characters: True
```

### -DependencyOrdered
Sorts results by reliance levels.
DepLevel always shown.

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
Exports results to an Excel workbook.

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

### D365Bap.Tools.UdePackageModel[]
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
