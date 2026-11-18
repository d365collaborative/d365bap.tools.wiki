---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/rest/api/power-platform/authorization/role-based-access-control/delete-role-assignment
schema: 2.0.0
---

# Set-BapToolsAuthProvider

## SYNOPSIS
Sets the token minting provider used by d365bap.tools.

## SYNTAX

### AzAccount (Default)
```
Set-BapToolsAuthProvider [-AzAccount] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### AzCli
```
Set-BapToolsAuthProvider [-AzCli] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Sets which provider mints access tokens.
Switching validates first and keeps the current provider on failure.

## EXAMPLES

### EXAMPLE 1
```
Set-BapToolsAuthProvider -AzAccount
```

Selects Az.Accounts for token acquisition.
It uses -AzAccount.

### EXAMPLE 2
```
Set-BapToolsAuthProvider -AzCli
```

Validates the Azure CLI installation and account context, then selects Azure CLI.
It uses -AzCli.

## PARAMETERS

### -AzCli
Use the Azure CLI for minting tokens.

```yaml
Type: SwitchParameter
Parameter Sets: AzCli
Aliases:

Required: True
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -AzAccount
Use the Az.Accounts module for minting tokens.

```yaml
Type: SwitchParameter
Parameter Sets: AzAccount
Aliases:

Required: True
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Void
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
