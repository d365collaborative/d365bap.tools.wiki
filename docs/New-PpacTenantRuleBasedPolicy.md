---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# New-PpacTenantRuleBasedPolicy

## SYNOPSIS
Create a tenant governance rule-based policy.

## SYNTAX

```
New-PpacTenantRuleBasedPolicy [-Name] <String> [-RuleSet] <Object[]> [-ProgressAction <ActionPreference>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Creates a governance rule-based policy definition through the Power
Platform API.

The rule set objects are passed through to the service.

## EXAMPLES

### EXAMPLE 1
```
New-PpacTenantRuleBasedPolicy -Name "Sharing baseline" -RuleSet @(@{ id = "Sharing"; version = "1.0"; inputs = @{} })
```

Creates a policy with a Sharing rule set.
It uses -Name to name the policy.
It uses -RuleSet to supply the rule set definitions.

## PARAMETERS

### -Name
The display name of the new policy.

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

### -RuleSet
One or more rule set objects with id, version, and inputs.

```yaml
Type: Object[]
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
