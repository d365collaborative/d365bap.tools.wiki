---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# Get-PpacTenantEntitlement

## SYNOPSIS
Get tenant licensing entitlements.

## SYNTAX

```
Get-PpacTenantEntitlement [[-EntitlementId] <String[]>] [-AsExcelOutput] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
Retrieves Power Platform licensing entitlements, including consumed
capacity, pay-as-you-go usage, and backing licenses.

## EXAMPLES

### EXAMPLE 1
```
Get-PpacTenantEntitlement
```

Lists every tenant licensing entitlement.

### EXAMPLE 2
```
Get-PpacTenantEntitlement -EntitlementId "AI"
```

Returns the AI licensing entitlement.
It uses -EntitlementId to select the entitlement.

### EXAMPLE 3
```
Get-PpacTenantEntitlement -EntitlementId "Power*"
```

Lists entitlements matching the filter.
It uses -EntitlementId to filter on the entitlement id.

### EXAMPLE 4
```
Get-PpacTenantEntitlement -AsExcelOutput
```

Exports tenant licensing entitlements to an Excel workbook.
It uses -AsExcelOutput to write an Excel file.

## PARAMETERS

### -EntitlementId
Entitlement id filter.
Wildcards are accepted; expansion misses skip quietly.

Default: *

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: *
Accept pipeline input: True (ByPropertyName)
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

### D365Bap.Tools.PpacTenantEntitlement[]
### System.Object[]
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS
