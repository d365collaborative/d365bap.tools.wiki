---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/rest/api/power-platform/environmentmanagement/environments/list-environments-for-user
schema: 2.0.0
---

# Get-PpacEnvironmentDlpPolicy

## SYNOPSIS
List classic DLP policies for an environment.

## SYNTAX

```
Get-PpacEnvironmentDlpPolicy [-EnvironmentId] <String> [[-PolicyId] <String>] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Retrieves classic DLP policies visible to an environment, including
inherited tenant policies.

IsEffective shows whether a policy applies to the environment.

## EXAMPLES

### EXAMPLE 1
```
Get-PpacEnvironmentDlpPolicy -EnvironmentId "00000000-0000-0000-0000-000000000000"
```

Lists the DLP policies for the environment.
It uses -EnvironmentId to select the environment.

### EXAMPLE 2
```
Get-PpacEnvironmentDlpPolicy -EnvironmentId "00000000-0000-0000-0000-000000000000" -PolicyId "*restrict*"
```

Lists policies that match the filter, effective or not.
It uses -EnvironmentId to select the environment.
It uses -PolicyId to filter on policy id or display name.

### EXAMPLE 3
```
Get-PpacEnvironmentDlpPolicy -EnvironmentId "00000000-0000-0000-0000-000000000000" -PolicyId "11111111-1111-1111-1111-111111111111"
```

Returns a policy by GUID or display name, effective or not.
It uses -EnvironmentId to select the environment.
It uses -PolicyId to select the policy.

### EXAMPLE 4
```
Get-PpacEnvironmentDlpPolicy -EnvironmentId "00000000-0000-0000-0000-000000000000" -AsExcelOutput
```

Exports effective DLP policies to an Excel workbook.
It uses -EnvironmentId to select the environment.
It uses -AsExcelOutput to write an Excel file.

## PARAMETERS

### -EnvironmentId
Environment name, GUID, or Power Platform environment identifier.

```yaml
Type: String
Parameter Sets: (All)
Aliases: PpacEnvId

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -PolicyId
Policy GUID, display name, or wildcard filter.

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

### -AsExcelOutput
Instructs the cmdlet to output the results as an Excel file.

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

### D365Bap.Tools.PpacEnvironmentDlpPolicy[]
### System.Object[]
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS
