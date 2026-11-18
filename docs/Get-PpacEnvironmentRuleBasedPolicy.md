---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell
schema: 2.0.0
---

# Get-PpacEnvironmentRuleBasedPolicy

## SYNOPSIS
List governance policies for an environment.

## SYNTAX

```
Get-PpacEnvironmentRuleBasedPolicy [-EnvironmentId] <String> [[-PolicyId] <String>] [[-Kind] <String>]
 [-AsExcelOutput] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Retrieves governance rule-based policies visible to an environment,
including inherited policies.
IsEffective shows whether a policy
applies.
Advanced connector policies can be requested separately.

## EXAMPLES

### EXAMPLE 1
```
Get-PpacEnvironmentRuleBasedPolicy -EnvironmentId "00000000-0000-0000-0000-000000000000"
```

Lists the policies for the environment.
It uses -EnvironmentId to select the environment.
It uses -Kind All by default.

### EXAMPLE 2
```
Get-PpacEnvironmentRuleBasedPolicy -EnvironmentId "00000000-0000-0000-0000-000000000000" -Kind Acp
```

Lists only advanced connector policies.
It uses -EnvironmentId to select the environment.
It uses -Kind to select the policy kind.

### EXAMPLE 3
```
Get-PpacEnvironmentRuleBasedPolicy -EnvironmentId "00000000-0000-0000-0000-000000000000" -PolicyId "11111111-1111-1111-1111-111111111111"
```

Returns a policy by GUID or display name.
It uses -EnvironmentId to select the environment.
It uses -PolicyId to select the policy.
It uses -Kind All by default.

### EXAMPLE 4
```
Get-PpacEnvironmentRuleBasedPolicy -EnvironmentId "00000000-0000-0000-0000-000000000000" -AsExcelOutput
```

Exports effective policies to an Excel workbook.
It uses -EnvironmentId to select the environment.
It uses -AsExcelOutput to write an Excel file.
It uses -Kind All by default.

## PARAMETERS

### -EnvironmentId
Environment name, GUID, or Power Platform environment identifier.

```yaml
Type: String
Parameter Sets: (All)
Aliases: PpacEnvId

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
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

### D365Bap.Tools.PpacEnvironmentRuleBasedPolicy[]
### System.Object[]
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS
