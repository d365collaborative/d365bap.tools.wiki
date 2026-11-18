---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell
schema: 2.0.0
---

# Get-PpacRbacRole

## SYNOPSIS
List Power Platform RBAC role definitions in the tenant.

## SYNTAX

```
Get-PpacRbacRole [[-Role] <String>] [-AsExcelOutput] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Retrieves the Power Platform RBAC definitions through the Power
Platform API.

Each row identifies the definition, the scopes it can be assigned
at, and the permissions it grants.

## EXAMPLES

### EXAMPLE 1
```
Get-PpacRbacRole -Role "Power Platform *"
```

Lists roles with a matching name.
It uses -Role to filter on role id, name, or description and defaults to *.

### EXAMPLE 2
```
Get-PpacRbacRole -Role "*admin*" -AsExcelOutput
```

Exports matching roles to an Excel workbook.
It uses -Role to filter on role id, name, or description and defaults to *.
It uses -AsExcelOutput to write an Excel file.

## PARAMETERS

### -Role
Role id, name, or description filter.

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

### D365Bap.Tools.PpacRbacRole[]
### System.Object[]
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS
