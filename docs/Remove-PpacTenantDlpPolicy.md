---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/rest/api/power-platform/authorization/role-based-access-control/delete-role-assignment
schema: 2.0.0
---

# Remove-PpacTenantDlpPolicy

## SYNOPSIS
Delete a tenant classic DLP policy.

## SYNTAX

```
Remove-PpacTenantDlpPolicy [-PolicyId] <String> [-ProgressAction <ActionPreference>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Deletes a tenant-scoped classic data loss prevention policy through the
Business App Platform API.

## EXAMPLES

### EXAMPLE 1
```
Remove-PpacTenantDlpPolicy -PolicyId "11111111-1111-1111-1111-111111111111"
```

Deletes the tenant DLP policy.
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

### System.Void
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS
