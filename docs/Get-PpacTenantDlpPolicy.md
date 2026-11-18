---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# Get-PpacTenantDlpPolicy

## SYNOPSIS
List tenant-scoped classic DLP policies.

## SYNTAX

```
Get-PpacTenantDlpPolicy [[-PolicyId] <String>] [-AsExcelOutput] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
Retrieves tenant-scoped data loss prevention policies from the
Business App Platform API.

Environment-scoped policies are returned by Get-PpacEnvironmentDlpPolicy.

## EXAMPLES

### EXAMPLE 1
```
Get-PpacTenantDlpPolicy
```

Lists every tenant-scoped DLP policy.

### EXAMPLE 2
```
Get-PpacTenantDlpPolicy -PolicyId "*restrict*"
```

Lists tenant policies that match the display name filter.
It uses -PolicyId to filter on policy id or display name.

### EXAMPLE 3
```
Get-PpacTenantDlpPolicy -PolicyId "11111111-1111-1111-1111-111111111111"
```

Returns one tenant policy by GUID or display name.
It uses -PolicyId to select the policy.

### EXAMPLE 4
```
Get-PpacTenantDlpPolicy -AsExcelOutput
```

Exports tenant DLP policies to an Excel workbook.
It uses -AsExcelOutput to write an Excel file.

## PARAMETERS

### -PolicyId
Policy GUID, display name, or wildcard name filter.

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

### D365Bap.Tools.PpacTenantDlpPolicy[]
### System.Object[]
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS
