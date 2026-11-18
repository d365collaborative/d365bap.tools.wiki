---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# Get-PpacTenantConnector

## SYNOPSIS
List the tenant connector catalog.

## SYNTAX

```
Get-PpacTenantConnector [[-Name] <String>] [[-ConnectorId] <String>] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Retrieves the tenant-wide connector catalog that DLP and advanced
connector policies can govern.

The default environment is used as the catalog anchor.

## EXAMPLES

### EXAMPLE 1
```
Get-PpacTenantConnector
```

Lists the tenant connector catalog.

### EXAMPLE 2
```
Get-PpacTenantConnector -Name "*sql*"
```

Lists connectors that match the filter.
It uses -Name to filter on connector id, name, or display name.

### EXAMPLE 3
```
Get-PpacTenantConnector -ConnectorId "shared_office365"
```

Returns one connector from the tenant catalog.
It uses -ConnectorId to select the connector.

### EXAMPLE 4
```
Get-PpacTenantConnector -AsExcelOutput
```

Exports the tenant connector catalog to an Excel workbook.
It uses -AsExcelOutput to write an Excel file.

## PARAMETERS

### -Name
Connector id, name, or display name filter.
Wildcards are accepted.

Default: *

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: *
Accept pipeline input: False
Accept wildcard characters: True
```

### -ConnectorId
Returns one connector by its short name or full resource id.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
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

### D365Bap.Tools.PpacTenantConnector[]
### System.Object[]
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS
