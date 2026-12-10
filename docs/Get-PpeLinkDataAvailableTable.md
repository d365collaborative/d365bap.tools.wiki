---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# Get-PpeLinkDataAvailableTable

## SYNOPSIS
Get the tables that can be linked to Fabric or a data lake.

## SYNTAX

### Standard (Default)
```
Get-PpeLinkDataAvailableTable -EnvironmentId <String> -Kind <String> [-Name <String>] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### FullCatalog
```
Get-PpeLinkDataAvailableTable -EnvironmentId <String> -Kind <String> [-Name <String>] [-FullCatalog]
 [-AsExcelOutput] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Lists linkable tables from Dataverse metadata or the finance and operations catalog.
Rows share one base shape so consumers can read either source.

## EXAMPLES

### EXAMPLE 1
```
Get-PpeLinkDataAvailableTable -EnvironmentId "ContosoEnv" -Kind Dataverse
```

Lists Dataverse tables that can be linked.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Kind to read the Dataverse catalog.

### EXAMPLE 2
```
Get-PpeLinkDataAvailableTable -EnvironmentId "ContosoEnv" -Kind FinOps
```

Lists finance and operations tables that can be linked.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Kind to read the finance and operations catalog.

### EXAMPLE 3
```
Get-PpeLinkDataAvailableTable -EnvironmentId "ContosoEnv" -Kind Dataverse -FullCatalog
```

Lists every Dataverse metadata definition.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Kind to read the Dataverse catalog.
It uses -FullCatalog to include tables that cannot be linked.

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

### -Kind
Chooses the Dataverse metadata catalog or the finance and operations table catalog.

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

### -Name
Filter on table, collection, or display label.

Default: *

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: *
Accept pipeline input: False
Accept wildcard characters: True
```

### -FullCatalog
Returns every Dataverse metadata definition, not only link candidates.

```yaml
Type: SwitchParameter
Parameter Sets: FullCatalog
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -AsExcelOutput
Exports the retrieved tables to an Excel workbook.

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

### D365Bap.Tools.PpeLinkDataAvailableTable[]
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
