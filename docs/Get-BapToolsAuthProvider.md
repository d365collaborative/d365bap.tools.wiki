---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell
https://learn.microsoft.com/en-us/power-platform/admin/programmability-authentication-v2?tabs=powershell%2Cpowershell-interactive%2Cpowershell-confidential
schema: 2.0.0
---

# Get-BapToolsAuthProvider

## SYNOPSIS
Gets the token minting provider used by d365bap.tools.

## SYNTAX

```
Get-BapToolsAuthProvider [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Returns the configured token minting provider: AzAccount via Az.Accounts by default, or AzCli via the Azure CLI.

## EXAMPLES

### EXAMPLE 1
```
Get-BapToolsAuthProvider
```

Returns the currently configured token minting provider.

## PARAMETERS

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.String
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
