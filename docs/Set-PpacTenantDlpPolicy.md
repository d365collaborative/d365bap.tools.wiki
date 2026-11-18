---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/rest/api/power-platform/authorization/role-based-access-control/delete-role-assignment
schema: 2.0.0
---

# Set-PpacTenantDlpPolicy

## SYNOPSIS
Update a tenant classic DLP policy.

## SYNTAX

```
Set-PpacTenantDlpPolicy [-PolicyId] <String> [-Policy] <Object> [-ProgressAction <ActionPreference>] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Updates a tenant-scoped classic data loss prevention definition through the
Business App Platform API.

The supplied body is passed through to the service.

## EXAMPLES

### EXAMPLE 1
```
Set-PpacTenantDlpPolicy -PolicyId "11111111-1111-1111-1111-111111111111" -Policy @{ displayName = "Tenant baseline"; environmentType = "AllEnvironments" }
```

Replaces the tenant DLP policy body.
It uses -PolicyId to select the policy.
It uses -Policy to pass the replacement body.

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

### -Policy
Replacement policy body as a hashtable or PSCustomObject.

```yaml
Type: Object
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

### D365Bap.Tools.PpacTenantDlpPolicy
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS
