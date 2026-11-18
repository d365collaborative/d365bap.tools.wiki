---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# New-PpacTenantDlpPolicy

## SYNOPSIS
Create a tenant classic DLP policy.

## SYNTAX

```
New-PpacTenantDlpPolicy [-Policy] <Object> [-ProgressAction <ActionPreference>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Creates a tenant-scoped classic data loss prevention definition through the
Business App Platform API.

The supplied body is passed through to the service.

## EXAMPLES

### EXAMPLE 1
```
New-PpacTenantDlpPolicy -Policy @{ displayName = "Tenant baseline"; environmentType = "AllEnvironments" }
```

Creates a tenant DLP policy from the supplied body.
It uses -Policy to pass the policy body.

## PARAMETERS

### -Policy
Policy body as a hashtable or PSCustomObject.

```yaml
Type: Object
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

### D365Bap.Tools.PpacTenantDlpPolicy
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS
