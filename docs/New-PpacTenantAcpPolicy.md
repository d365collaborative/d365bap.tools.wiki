---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# New-PpacTenantAcpPolicy

## SYNOPSIS
Create a tenant advanced connector policy.

## SYNTAX

```
New-PpacTenantAcpPolicy [-Name] <String> [-ConnectorId] <String[]> [-ProgressAction <ActionPreference>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Creates an advanced connector policy with a ConnectorManagement rule
set that allows the supplied connectors.

Allowed actions and connection types default to AllAllowed.

## EXAMPLES

### EXAMPLE 1
```
New-PpacTenantAcpPolicy -Name "Contoso ACP baseline" -ConnectorId "shared_office365", "shared_sql"
```

Creates an ACP policy that allows Office 365 Outlook and SQL Server.
It uses -Name to name the policy.
It uses -ConnectorId to list the allowed connectors.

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

### -ConnectorId
Connector short names or full connector resource ids to allow.

```yaml
Type: String[]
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

### D365Bap.Tools.PpacTenantAcpPolicy
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS
