---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# Get-PpacTenantCapacity

## SYNOPSIS
Get tenant capacity totals.

## SYNTAX

```
Get-PpacTenantCapacity [[-CapacityType] <String[]>] [-Full] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Retrieves Power Platform tenant capacity, including base, incremental, and add-on totals with consumption and backing licenses.

## EXAMPLES

### EXAMPLE 1
```
Get-PpacTenantCapacity
```

Lists every tenant capacity type.

### EXAMPLE 2
```
Get-PpacTenantCapacity -CapacityType "Database"
```

Shows the Database capacity totals.
It uses -CapacityType to select the Database type.

### EXAMPLE 3
```
Get-PpacTenantCapacity -CapacityType Ppac
```

Shows the Dataverse capacity totals.
It uses -CapacityType to select the Ppac alias.

### EXAMPLE 4
```
Get-PpacTenantCapacity -CapacityType FinOps
```

Shows FinOps capacity types only.
It uses -CapacityType to select the FinOps alias.

### EXAMPLE 5
```
Get-PpacTenantCapacity -Full
```

Lists one row per backing license.
It uses -Full to expand license rows.

### EXAMPLE 6
```
Get-PpacTenantCapacity -CapacityType "Api*"
```

Shows PPR and computed AOS tier rows.
It uses -CapacityType to select ApiCallCount and ApiCallCountAos.

### EXAMPLE 7
```
Get-PpacTenantCapacity -AsExcelOutput
```

Exports tenant capacities to an Excel workbook.
It uses -AsExcelOutput to write an Excel file.

## PARAMETERS

### -CapacityType
Type filter.
Wildcards plus Ppac, Dataverse, FinOps, M365, Trial, SubscriptionTrial.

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

### -Full
Emits one row per backing license.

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

### D365Bap.Tools.PpacTenantCapacity[]
### D365Bap.Tools.PpacTenantCapacityLicense[]
### System.Object[]
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS

[https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math](https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math)
