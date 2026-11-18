---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/rest/api/power-platform/authorization/role-based-access-control/delete-role-assignment
schema: 2.0.0
---

# Set-PpacTenantAcpPolicy

## SYNOPSIS
Update a tenant advanced connector policy.

## SYNTAX

```
Set-PpacTenantAcpPolicy [-PolicyId] <String> [[-Name] <String>] [[-ConnectorId] <String[]>]
 [-ProgressAction <ActionPreference>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Updates an advanced connector policy definition through the Power
Platform API.

Supplying connectors replaces the existing allowlist.

## EXAMPLES

### EXAMPLE 1
```
Set-PpacTenantAcpPolicy -PolicyId "11111111-1111-1111-1111-111111111111" -Name "Updated ACP baseline"
```

Renames the ACP policy.
It uses -PolicyId to select the policy.
It uses -Name to set the new display name.

### EXAMPLE 2
```
Set-PpacTenantAcpPolicy -PolicyId "11111111-1111-1111-1111-111111111111" -ConnectorId "shared_office365", "shared_sql"
```

Replaces the ACP allowlist.
It uses -PolicyId to select the policy.
It uses -ConnectorId to replace the allowed connectors.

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

### -ConnectorId
Replacement connector short names or full connector resource ids.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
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
