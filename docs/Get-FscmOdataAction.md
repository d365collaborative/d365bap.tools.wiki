---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell
https://learn.microsoft.com/en-us/power-platform/admin/programmability-authentication-v2?tabs=powershell%2Cpowershell-interactive%2Cpowershell-confidential
schema: 2.0.0
---

# Get-FscmOdataAction

## SYNOPSIS
Get OData action metadata from a Finance and Operations environment.

## SYNTAX

```
Get-FscmOdataAction [-EnvironmentId] <String> [[-Entity] <String>] [[-Name] <String>] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Reads the /metadata/PublicEntities endpoint and returns one object per OData action.
Each row carries identifiers, binding, return, and parameter details.

## EXAMPLES

### EXAMPLE 1
```
Get-FscmOdataAction -EnvironmentId "ContosoEnv" -Entity "DataManagementEntity"
```

Lists actions bound to one entity.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Entity "DataManagementEntity" to pick the entity.

### EXAMPLE 2
```
Get-FscmOdataAction -EnvironmentId "ContosoEnv" -Entity "DataManagementEntities" -Name "*Version*"
```

Finds actions with a wildcard filter.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Entity "DataManagementEntities" to pick the collection.
It uses -Name "*Version*" to match many actions.

### EXAMPLE 3
```
Get-FscmOdataAction -EnvironmentId "ContosoEnv" -Name "*Version*"
```

Finds actions across every entity.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Name "*Version*" to match many actions.

### EXAMPLE 4
```
Get-FscmOdataAction -EnvironmentId "ContosoEnv" -Entity "DataManagementEntity" -AsExcelOutput
```

Exports actions for one entity to a workbook.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Entity "DataManagementEntity" to pick the entity.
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

### -Entity
Filter on entity or collection value.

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

### -Name
Filter on action value.

Default: *

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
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

### D365Bap.Tools.FscmOdataAction[]
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
