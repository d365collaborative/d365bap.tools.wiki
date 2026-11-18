---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# Get-UnifiedEnvironmentModule

## SYNOPSIS
Get UDE environment modules.

## SYNTAX

```
Get-UnifiedEnvironmentModule [-EnvironmentId] <String> [-LatestOnly] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Gets the UDE environment modules for a specified environment.

## EXAMPLES

### EXAMPLE 1
```
Get-UnifiedEnvironmentModule -EnvironmentId "env-123"
```

It retrieves all UDE environment modules for the environment id.
It uses -EnvironmentId "env-123" to select the environment.

### EXAMPLE 2
```
Get-UnifiedEnvironmentModule -EnvironmentId "env-123" -LatestOnly
```

It retrieves only the latest UDE environment module for the environment.
It uses -EnvironmentId "env-123" to select the environment.
It uses -LatestOnly to keep the module with the newest modified date.

### EXAMPLE 3
```
Get-UnifiedEnvironmentModule -EnvironmentId "env-123" -AsExcelOutput
```

It retrieves all UDE environment modules for the environment id.
It uses -EnvironmentId "env-123" to select the environment.
It uses -AsExcelOutput to write the results into an Excel file.

## PARAMETERS

### -EnvironmentId
The id of the environment that you want to work against

```yaml
Type: String
Parameter Sets: (All)
Aliases: PpacEnvId

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -LatestOnly
Instructs the cmdlet to return only the latest module.

Is based on the modified date.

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
Instructs the function to export the results to an Excel file.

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

### D365Bap.Tools.UdeEnvironmentModule[]
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
