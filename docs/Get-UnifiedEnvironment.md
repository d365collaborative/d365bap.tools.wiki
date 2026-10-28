---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version:
schema: 2.0.0
---

# Get-UnifiedEnvironment

## SYNOPSIS
Get Unified Environments from Power Platform Admin Center.

## SYNTAX

### Default (Default)
```
Get-UnifiedEnvironment [-EnvironmentId <String>] [-AsExcelOutput] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

### SkipVersion
```
Get-UnifiedEnvironment [-EnvironmentId <String>] [-SkipVersionDetails] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### UdeOnly
```
Get-UnifiedEnvironment [-EnvironmentId <String>] [-UdeOnly] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### UseOnly
```
Get-UnifiedEnvironment [-EnvironmentId <String>] [-UseOnly] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Retrieves information about Unified Environments in Power Platform Admin Center (PPAC).

Support D365 Finance and Operations, either Developer Edition (UDE) or Unified Sandbox Environment (USE).

## EXAMPLES

### EXAMPLE 1
```
Get-UnifiedEnvironment
```

It will retrieve all available UDE, USE, and UPE environments.

### EXAMPLE 2
```
Get-UnifiedEnvironment -EnvironmentId "env-123"
```

It will retrieve a single UDE, USE, or UPE environment.
It applies -EnvironmentId to match name, GUID, or LCS ID.

### EXAMPLE 3
```
Get-UnifiedEnvironment -SkipVersionDetails
```

It will retrieve all environments without version details.
It applies -SkipVersionDetails to skip the version lookup.

### EXAMPLE 4
```
Get-UnifiedEnvironment -UdeOnly
```

It will retrieve only UDE environments.
It applies -UdeOnly to exclude USE environments.

### EXAMPLE 5
```
Get-UnifiedEnvironment -UseOnly
```

It will retrieve only USE environments.
It applies -UseOnly to exclude UDE environments.

### EXAMPLE 6
```
Get-UnifiedEnvironment -AsExcelOutput
```

It will export the retrieved environments to an Excel file.
It applies -AsExcelOutput to write the results to Excel.

## PARAMETERS

### -EnvironmentId
Environment name, GUID, or LCS ID to retrieve.
Supports wildcards.

Default: "*".

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: *
Accept pipeline input: False
Accept wildcard characters: False
```

### -SkipVersionDetails
Skips the per-environment version lookup for faster results.

```yaml
Type: SwitchParameter
Parameter Sets: SkipVersion
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -UdeOnly
Instructs the function to only return UDE environments.

```yaml
Type: SwitchParameter
Parameter Sets: UdeOnly
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -UseOnly
Instructs the function to only return USE environments.

```yaml
Type: SwitchParameter
Parameter Sets: UseOnly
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

### System.Object[]
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
