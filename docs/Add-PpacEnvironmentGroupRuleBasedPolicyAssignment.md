---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell
schema: 2.0.0
---

# Add-PpacEnvironmentGroupRuleBasedPolicyAssignment

## SYNOPSIS
Assign a governance policy to an environment group.

## SYNTAX

```
Add-PpacEnvironmentGroupRuleBasedPolicyAssignment [-EnvironmentGroupId] <String> [-PolicyId] <String>
 [-ProgressAction <ActionPreference>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Creates a governance rule-based policy assignment for an environment
group through the Power Platform API.

## EXAMPLES

### EXAMPLE 1
```
Add-PpacEnvironmentGroupRuleBasedPolicyAssignment -EnvironmentGroupId "00000000-0000-0000-0000-000000000000" -PolicyId "11111111-1111-1111-1111-111111111111"
```

Assigns the policy to the group.
It uses -EnvironmentGroupId to select the group.
It uses -PolicyId to select the policy.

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
Policy GUID or display name.
Multiple name matches are rejected.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### D365Bap.Tools.PpacEnvironmentGroupRuleBasedPolicy
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS
