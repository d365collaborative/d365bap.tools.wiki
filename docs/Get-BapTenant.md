---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell
https://learn.microsoft.com/en-us/power-platform/admin/programmability-authentication-v2?tabs=powershell%2Cpowershell-interactive%2Cpowershell-confidential
schema: 2.0.0
---

# Get-BapTenant

## SYNOPSIS
Retrieves the available Azure tenants.

## SYNTAX

### Default (Default)
```
Get-BapTenant [-Upn <String>] [-TenantId <String>] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### Excel
```
Get-BapTenant [-Upn <String>] [-TenantId <String>] [-AsExcelOutput] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

### HashTable
```
Get-BapTenant [-Upn <String>] [-TenantId <String>] [-AsHashTable] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
Reads the tenant and account pairs from the local Azure context cache.
The auth provider set with Set-BapToolsAuthProvider selects Azure CLI or Az.Accounts data, and cached profile files are used when the provider call fails.

## EXAMPLES

### EXAMPLE 1
```
Get-BapTenant
```

Lists the cached Azure tenants.
It uses the default -Upn * for all accounts.
It uses the default -TenantId * for all tenants.

### EXAMPLE 2
```
Get-BapTenant -Upn "alex@contoso.com"
```

Filters the cached tenants for one account.
It filters on -Upn alex@contoso.com.
It uses the default -TenantId * for all tenants.

### EXAMPLE 3
```
Get-BapTenant -TenantId "12345678-90ab-cdef-1234-567890abcdef"
```

Filters the cached tenants for one tenant ID.
It filters on -TenantId 12345678-90ab-cdef-1234-567890abcdef.
It uses the default -Upn * for all accounts.

### EXAMPLE 4
```
Get-BapTenant -AsExcelOutput
```

Exports the cached tenants to an Excel file.
It uses -AsExcelOutput to write the Get-BapTenant worksheet.
It uses the default -Upn * for all accounts.

### EXAMPLE 5
```
Get-BapTenant -AsHashTable
```

Returns the cached tenants as a hashtable.
It uses -AsHashTable to convert the results to a hashtable.
It uses the default -TenantId * for all tenants.

## PARAMETERS

### -Upn
Specifies the User Principal Name (UPN) to match.
Supports wildcards.

Default: * (all UPNs)

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: *
Accept pipeline input: False
Accept wildcard characters: True
```

### -TenantId
Specifies the tenant ID to match.
Supports wildcards.

Default: * (all tenants)

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: *
Accept pipeline input: False
Accept wildcard characters: True
```

### -AsExcelOutput
Exports the results to an Excel file instead of the console.

```yaml
Type: SwitchParameter
Parameter Sets: Excel
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -AsHashTable
Returns the results as a hashtable instead of objects.

```yaml
Type: SwitchParameter
Parameter Sets: HashTable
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

### D365Bap.Tools.TenantCredential[]
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
