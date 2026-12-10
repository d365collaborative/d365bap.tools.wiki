---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# Get-PpeLinkDataSchedule

## SYNOPSIS
Get the sync schedules behind Link data profiles.

## SYNTAX

```
Get-PpeLinkDataSchedule [-EnvironmentId] <String> [[-LinkProfileId] <Guid>] [-IncludeManaged] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Lists one row per schedule with its type, interval, unit, and state.
Schedules belong to the link profile, not to individual tables.

## EXAMPLES

### EXAMPLE 1
```
Get-PpeLinkDataSchedule -EnvironmentId "ContosoEnv"
```

Lists the schedules for the visible links.
It uses -EnvironmentId to select the "ContosoEnv" environment.

### EXAMPLE 2
```
Get-PpeLinkData -EnvironmentId "ContosoEnv" | Get-PpeLinkDataSchedule
```

Lists the schedules for every configured link.
It uses -EnvironmentId to select the "ContosoEnv" environment.

### EXAMPLE 3
```
Get-PpeLinkDataSchedule -EnvironmentId "ContosoEnv" -IncludeManaged
```

Includes schedules from managed profiles that Maker hides.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -IncludeManaged to add the hidden profiles.

### EXAMPLE 4
```
Get-PpeLinkDataSchedule -EnvironmentId "ContosoEnv" -AsExcelOutput
```

Exports the schedules to an Excel workbook.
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
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -LinkProfileId
Limits the results to one link profile.

```yaml
Type: Guid
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: True (ByPropertyName)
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
Exports the retrieved schedules to an Excel workbook.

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

### D365Bap.Tools.PpeLinkDataSchedule[]
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
