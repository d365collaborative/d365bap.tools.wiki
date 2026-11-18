---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/rest/api/power-platform/authorization/role-based-access-control/delete-role-assignment
schema: 2.0.0
---

# Remove-PpacTenantRuleBasedPolicyRuleSet

## SYNOPSIS
Remove a rule set from a tenant governance policy.

## SYNTAX

```
Remove-PpacTenantRuleBasedPolicyRuleSet [-PolicyId] <String> [-RuleSetId] <String>
 [-ProgressAction <ActionPreference>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Removes one rule set from a governance rule-based policy definition
through the Power Platform API.

## EXAMPLES

### EXAMPLE 1
```
Remove-PpacTenantRuleBasedPolicyRuleSet -PolicyId "11111111-1111-1111-1111-111111111111" -RuleSetId "ConnectorManagement"
```

Removes the ConnectorManagement rule set from the policy.
It uses -PolicyId to select the policy.
It uses -RuleSetId to select the rule set.

## PARAMETERS

### -PolicyId
Policy GUID or display name.
Multiple name matches are rejected.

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

### -RuleSetId
The rule set id to remove, such as ConnectorManagement.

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

### D365Bap.Tools.PpacTenantRuleBasedPolicy
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS
