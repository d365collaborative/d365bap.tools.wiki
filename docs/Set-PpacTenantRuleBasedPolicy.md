---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/rest/api/power-platform/authorization/role-based-access-control/delete-role-assignment
schema: 2.0.0
---

# Set-PpacTenantRuleBasedPolicy

## SYNOPSIS
Update a tenant governance rule-based policy.

## SYNTAX

```
Set-PpacTenantRuleBasedPolicy [-PolicyId] <String> [[-Name] <String>] [[-RuleSet] <Object[]>] [-Merge]
 [-ProgressAction <ActionPreference>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Updates a governance rule-based policy definition through the Power
Platform API.

Rule sets are replaced unless a partial update is requested.

## EXAMPLES

### EXAMPLE 1
```
Set-PpacTenantRuleBasedPolicy -PolicyId "11111111-1111-1111-1111-111111111111" -Name "Updated baseline"
```

Renames the policy.
It uses -PolicyId to select the policy.
It uses -Name to set the new display name.

### EXAMPLE 2
```
Set-PpacTenantRuleBasedPolicy -PolicyId "11111111-1111-1111-1111-111111111111" -RuleSet @(@{ id = "Sharing"; version = "1.0"; inputs = @{} })
```

Replaces the policy rule sets.
It uses -PolicyId to select the policy.
It uses -RuleSet to replace the rule set definitions.

### EXAMPLE 3
```
Set-PpacTenantRuleBasedPolicy -PolicyId "11111111-1111-1111-1111-111111111111" -RuleSet @(@{ id = "Sharing"; version = "1.0"; inputs = @{} }) -Merge
```

Merges one rule set into the policy.
It uses -PolicyId to select the policy.
It uses -RuleSet to supply the rule set definition.
It uses -Merge to merge instead of replace.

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

### -Name
The new display name for the policy.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -RuleSet
Replacement rule set objects with id, version, and inputs.

```yaml
Type: Object[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Merge
Merges the supplied rule sets into the existing policy instead of
replacing them.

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

### D365Bap.Tools.PpacTenantRuleBasedPolicy
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS
