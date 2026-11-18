---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# Get-PpacTenantRuleBasedPolicy

## SYNOPSIS
List tenant governance rule-based policies.

## SYNTAX

```
Get-PpacTenantRuleBasedPolicy [[-PolicyId] <String>] [[-Kind] <String>] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Retrieves every governance rule-based policy definition in the tenant
through the Power Platform API.

Only advanced connector policies are returned when the ACP view is
requested.

## EXAMPLES

### EXAMPLE 1
```
Get-PpacTenantRuleBasedPolicy
```

Lists every governance rule-based policy.
It uses -Kind All by default.

### EXAMPLE 2
```
Get-PpacTenantRuleBasedPolicy -Kind Acp
```

Lists only advanced connector policies.
It uses -Kind to select the policy kind.

### EXAMPLE 3
```
Get-PpacTenantRuleBasedPolicy -PolicyId "*baseline*"
```

Lists policies that match the name filter.
It uses -PolicyId to filter on policy id or display name.
It uses -Kind All by default.

### EXAMPLE 4
```
Get-PpacTenantRuleBasedPolicy -PolicyId "11111111-1111-1111-1111-111111111111"
```

Returns one policy by GUID or display name.
It uses -PolicyId to select the policy.
It uses -Kind All by default.

### EXAMPLE 5
```
Get-PpacTenantRuleBasedPolicy -AsExcelOutput
```

Exports tenant rule-based policies to an Excel workbook.
It uses -AsExcelOutput to write an Excel file.
It uses -Kind All by default.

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

### -Kind
All returns every rule-based policy.
Acp returns ACP policies only.

Default: All

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: All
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

### D365Bap.Tools.PpacTenantRuleBasedPolicy[]
### System.Object[]
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS
