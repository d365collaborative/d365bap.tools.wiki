---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# Get-PpeLinkDataTable

## SYNOPSIS
Get configured tables for Fabric and data lake links.

## SYNTAX

```
Get-PpeLinkDataTable [-EnvironmentId] <String> [[-Name] <String>] [[-LinkProfileId] <Guid>] [[-Kind] <String>]
 [-IncludeManaged] [-AsExcelOutput] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Returns one row per configured profile membership with sync and shortcut status.

Dataverse tables use entity metadata.
Finance and operations tables use the FnO table catalog when it is reachable.

## EXAMPLES

### EXAMPLE 1
```
Get-PpeLinkDataTable -EnvironmentId "ContosoEnv"
```

Lists every linked table in the environment.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It includes both kinds when -Kind is omitted.

### EXAMPLE 2
```
Get-PpeLinkData -EnvironmentId "ContosoEnv" | Get-PpeLinkDataTable
```

Lists the tables for every configured link.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It includes both kinds when -Kind is omitted.

### EXAMPLE 3
```
Get-PpeLinkDataTable -EnvironmentId "ContosoEnv" -Name "systemuser"
```

Finds one linked table by exact name.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Name "systemuser" to match one table.
It includes both kinds when -Kind is omitted.

### EXAMPLE 4
```
Get-PpeLinkDataTable -EnvironmentId "ContosoEnv" -Name "msdyn_*"
```

Finds linked tables with a wildcard filter.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Name "msdyn_*" to match many tables.
It includes both kinds when -Kind is omitted.

### EXAMPLE 5
```
Get-PpeLinkDataTable -EnvironmentId "ContosoEnv" -AsExcelOutput
```

Exports every linked table to an Excel workbook.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -AsExcelOutput to write the rows to a workbook.
It includes both kinds when -Kind is omitted.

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
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Name
Filter on entity, profile entity, or unique name.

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

### -LinkProfileId
Limits the results to one link profile.

```yaml
Type: Guid
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Kind
Limits results to Dataverse or FinOps.
The default includes both.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -IncludeManaged
Includes memberships on managed profiles.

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

### D365Bap.Tools.PpeLinkDataTable[]
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
