---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell
schema: 2.0.0
---

# Get-PpacEnvironmentGroupRuleBasedPolicy

## SYNOPSIS
List governance policies for an environment group.

## SYNTAX

```
Get-PpacEnvironmentGroupRuleBasedPolicy [-EnvironmentGroupId] <String> [[-PolicyId] <String>]
 [[-Kind] <String>] [-AsExcelOutput] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Retrieves governance rule-based policies visible to an environment
group through the Power Platform API.

IsEffective shows whether a policy is assigned to the group.
Only
advanced connector policies are returned when the ACP view is requested.

## EXAMPLES

### EXAMPLE 1
```
Get-PpacEnvironmentGroupRuleBasedPolicy -EnvironmentGroupId "00000000-0000-0000-0000-000000000000"
```

Lists the policies for the group.
It uses -EnvironmentGroupId to select the group.
It uses -Kind All by default.

### EXAMPLE 2
```
Get-PpacEnvironmentGroupRuleBasedPolicy -EnvironmentGroupId "00000000-0000-0000-0000-000000000000" -Kind Acp
```

Lists the advanced connector policies for the group.
It uses -EnvironmentGroupId to select the group.
It uses -Kind to select the policy kind.

### EXAMPLE 3
```
Get-PpacEnvironmentGroupRuleBasedPolicy -EnvironmentGroupId "00000000-0000-0000-0000-000000000000" -PolicyId "11111111-1111-1111-1111-111111111111"
```

Returns a policy by GUID or display name.
It uses -EnvironmentGroupId to select the group.
It uses -PolicyId to select the policy.
It uses -Kind All by default.

### EXAMPLE 4
```
Get-PpacEnvironmentGroupRuleBasedPolicy -EnvironmentGroupId "00000000-0000-0000-0000-000000000000" -AsExcelOutput
```

Exports group policies to an Excel workbook.
It uses -EnvironmentGroupId to select the group.
It uses -AsExcelOutput to write an Excel file.
It uses -Kind All by default.

## PARAMETERS

### -EnvironmentGroupId
The unique identifier of the environment group.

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

### -PolicyId
Policy GUID, display name, or wildcard filter.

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

### -Kind
All returns every rule-based policy.
Acp returns ACP policies only.

Default: All

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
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

### D365Bap.Tools.PpacEnvironmentGroupRuleBasedPolicy[]
### System.Object[]
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS
