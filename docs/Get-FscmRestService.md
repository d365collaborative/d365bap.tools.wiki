---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell
https://learn.microsoft.com/en-us/power-platform/admin/programmability-authentication-v2?tabs=powershell%2Cpowershell-interactive%2Cpowershell-confidential
schema: 2.0.0
---

# Get-FscmRestService

## SYNOPSIS
Get REST service metadata from a Finance and Operations environment.

## SYNTAX

```
Get-FscmRestService [-EnvironmentId] <String> [[-Name] <String>] [[-TraverseTo] <String>] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Reads the /api/services endpoint and returns one object per node at the
requested depth.
Higher-level identifiers stay populated, and each row
carries an error message when a request fails.

## EXAMPLES

### EXAMPLE 1
```
Get-FscmRestService -EnvironmentId "ContosoEnv"
```

Lists every service group in the environment.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses the default -TraverseTo ServiceGroup.

### EXAMPLE 2
```
Get-FscmRestService -EnvironmentId "ContosoEnv" -TraverseTo Service
```

Lists every service within each service group.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -TraverseTo Service to expand one level deeper.

### EXAMPLE 3
```
Get-FscmRestService -EnvironmentId "ContosoEnv" -TraverseTo Operation -Name "*Sales*"
```

Finds operations whose group, service, or operation name contains "Sales".
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -TraverseTo Operation to return one row per operation.
It uses -Name "*Sales*" to filter the hierarchy by wildcard.

### EXAMPLE 4
```
Get-FscmRestService -EnvironmentId "ContosoEnv" -TraverseTo Detail -Name "SalesOrderService"
```

Returns one row per operation parameter for matching names.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -TraverseTo Detail to return the parameter level.
It uses -Name "SalesOrderService" to filter the hierarchy.

### EXAMPLE 5
```
Get-FscmRestService -EnvironmentId "ContosoEnv" -TraverseTo Detail -AsExcelOutput
```

Exports full parameter details to an Excel workbook.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -TraverseTo Detail to return the parameter level.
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
Filter on service group, service, operation, or parameter name.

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

### -TraverseTo
Controls how deep the service hierarchy is expanded.

Default: ServiceGroup

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: ServiceGroup
Accept pipeline input: False
Accept wildcard characters: False
```

### -AsExcelOutput
Exports the retrieved metadata to an Excel workbook.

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

### D365Bap.Tools.FscmRestService[]
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
