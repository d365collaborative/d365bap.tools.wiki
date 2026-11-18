---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/rest/api/power-platform/authorization/role-based-access-control/delete-role-assignment
schema: 2.0.0
---

# Remove-PpacTenantAcpPolicyRuleSet

## SYNOPSIS
Remove the ACP rule set from a tenant policy.

## SYNTAX

```
Remove-PpacTenantAcpPolicyRuleSet [-PolicyId] <String> [-ProgressAction <ActionPreference>] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Removes the ConnectorManagement rule set from a governance policy
through the Power Platform API.

## EXAMPLES

### EXAMPLE 1
```
Remove-PpacTenantAcpPolicyRuleSet -PolicyId "11111111-1111-1111-1111-111111111111"
```

Removes the ACP rule set from the policy.
It uses -PolicyId to select the policy.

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### D365Bap.Tools.PpacTenantAcpPolicy
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS
