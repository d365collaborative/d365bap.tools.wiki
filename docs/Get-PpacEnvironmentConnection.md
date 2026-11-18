---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/rest/api/power-platform/environmentmanagement/environments/list-environments-for-user
schema: 2.0.0
---

# Get-PpacEnvironmentConnection

## SYNOPSIS
List maker connections in a Power Platform environment.

## SYNTAX

```
Get-PpacEnvironmentConnection [-EnvironmentId] <String> [[-Name] <String>] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Retrieves the maker connections for an environment through the Power
Platform API and the Power Platform SDK.

Each row identifies the connection, the connector it belongs to, the
account, the status, and the environment.

## EXAMPLES

### EXAMPLE 1
```
Get-PpacEnvironmentConnection -EnvironmentId "00000000-0000-0000-0000-000000000000"
```

Lists the connections in the environment.
It uses -EnvironmentId to select the environment.

### EXAMPLE 2
```
Get-PpacEnvironmentConnection -EnvironmentId "00000000-0000-0000-0000-000000000000" -Name "*salesforce*"
```

Lists connections that match the filter.
It uses -EnvironmentId to select the environment.
It uses -Name to filter on connection or connector details.

### EXAMPLE 3
```
Get-PpacEnvironmentConnection -EnvironmentId "00000000-0000-0000-0000-000000000000" -AsExcelOutput
```

Exports the connection inventory to an Excel workbook.
It uses -EnvironmentId to select the environment.
It uses -AsExcelOutput to write an Excel file.

## PARAMETERS

### -EnvironmentId
Environment name, GUID, or Power Platform environment identifier.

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

### -Name
Connection or connector id, name, or display name filter.

Wildcards are accepted.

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
Instructs the cmdlet to output the results as an Excel file.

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

### D365Bap.Tools.PpacEnvironmentConnection[]
### System.Object[]
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS
