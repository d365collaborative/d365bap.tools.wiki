---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell
https://learn.microsoft.com/en-us/power-platform/admin/programmability-authentication-v2?tabs=powershell%2Cpowershell-interactive%2Cpowershell-confidential
schema: 2.0.0
---

# Get-FscmUser

## SYNOPSIS
Get records from a Finance and Operations environment.

## SYNTAX

```
Get-FscmUser [-EnvironmentId] <String> [[-User] <String>] [-IncludeMicrosoftAccounts] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Reads the SystemUsers endpoint and returns one object per record.
Each row carries identifiers and contact details.

## EXAMPLES

### EXAMPLE 1
```
Get-FscmUser -EnvironmentId "ContosoEnv" -User "Admin"
```

Finds one record by exact value.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -User "Admin" to match one record.

### EXAMPLE 2
```
Get-FscmUser -EnvironmentId "ContosoEnv" -User "*admin*"
```

Finds records with a wildcard filter.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -User "*admin*" to match many records.

### EXAMPLE 3
```
Get-FscmUser -EnvironmentId "ContosoEnv" -IncludeMicrosoftAccounts
```

Lists every record including vendor accounts.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -IncludeMicrosoftAccounts to include vendor accounts.

### EXAMPLE 4
```
Get-FscmUser -EnvironmentId "ContosoEnv" -IncludeMicrosoftAccounts -AsExcelOutput
```

Exports every record to an Excel workbook.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -IncludeMicrosoftAccounts to include vendor accounts.
It uses -AsExcelOutput to write the rows to a workbook.

## PARAMETERS

### -EnvironmentId
Environment name, environment GUID (PPAC), or LCS environment ID.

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

### -User
Filter on identifier or value.

Default: *

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: *
Accept pipeline input: False
Accept wildcard characters: True
```

### -IncludeMicrosoftAccounts
Includes accounts hosted by the vendor.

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

### -AsExcelOutput
Exports the retrieved metadata to an Excel workbook.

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

### D365Bap.Tools.FscmUser[]
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
