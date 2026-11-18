---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell
https://learn.microsoft.com/en-us/power-platform/admin/programmability-authentication-v2?tabs=powershell%2Cpowershell-interactive%2Cpowershell-confidential
schema: 2.0.0
---

# Get-FscmDmfEntity

## SYNOPSIS
Get DMF entity metadata from a Finance and Operations environment.

## SYNTAX

```
Get-FscmDmfEntity [-EnvironmentId] <String> [[-Name] <String>] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Reads the /Metadata/DataEntities endpoint and returns one object per DMF entity.
Each row carries identifiers, category, and a joined list of fields.

## EXAMPLES

### EXAMPLE 1
```
Get-FscmDmfEntity -EnvironmentId "ContosoEnv"
```

Lists every DMF entity in the environment.
It uses -EnvironmentId to select the "ContosoEnv" environment.

### EXAMPLE 2
```
Get-FscmDmfEntity -EnvironmentId "ContosoEnv" -Name "CustCustomerV3Entity"
```

Finds one DMF entity by exact name.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Name "CustCustomerV3Entity" to match one entity.

### EXAMPLE 3
```
Get-FscmDmfEntity -EnvironmentId "ContosoEnv" -Name "*Customer*"
```

Finds DMF entities with a wildcard filter.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Name "*Customer*" to match many entities.

### EXAMPLE 4
```
Get-FscmDmfEntity -EnvironmentId "ContosoEnv" -Name "CustomersV3"
```

Finds DMF entities by public collection name.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Name "CustomersV3" to match the collection.

### EXAMPLE 5
```
Get-FscmDmfEntity -EnvironmentId "ContosoEnv" -AsExcelOutput
```

Exports every DMF entity to an Excel workbook.
It uses -EnvironmentId to select the "ContosoEnv" environment.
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
Filter on entity, public entity, or public collection name.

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

### D365Bap.Tools.FscmDmfEntity[]
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
