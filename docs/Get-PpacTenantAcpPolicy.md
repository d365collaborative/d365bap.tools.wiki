---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell
https://learn.microsoft.com/en-us/power-platform/admin/programmability-authentication-v2?tabs=powershell%2Cpowershell-interactive%2Cpowershell-confidential
schema: 2.0.0
---

# Get-PpacTenantAcpPolicy

## SYNOPSIS
List tenant advanced connector policies.

## SYNTAX

```
Get-PpacTenantAcpPolicy [[-PolicyId] <String>] [-ExpandConnectors] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Returns governance rule-based policies that contain a
ConnectorManagement rule set.

An expanded allowlist view is available when requested.

## EXAMPLES

### EXAMPLE 1
```
Get-PpacTenantAcpPolicy
```

Lists every advanced connector policy.

### EXAMPLE 2
```
Get-PpacTenantAcpPolicy -PolicyId "11111111-1111-1111-1111-111111111111"
```

Returns one policy by GUID or display name.
It uses -PolicyId to select the policy.

### EXAMPLE 3
```
Get-PpacTenantAcpPolicy -ExpandConnectors
```

Returns one row per allowed connector.
It uses -ExpandConnectors to expand the allowlist.

### EXAMPLE 4
```
Get-PpacTenantAcpPolicy -AsExcelOutput
```

Exports ACP policies to an Excel workbook.
It uses -AsExcelOutput to write an Excel file.

## PARAMETERS

### -PolicyId
Policy GUID, display name, or wildcard filter.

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

### -ExpandConnectors
Returns one row per allowed connector instead of one row per policy.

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

### D365Bap.Tools.PpacTenantAcpPolicy[]
### System.Object[]
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS
