---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/rest/api/power-platform/environmentmanagement/environments/list-environments-for-user
schema: 2.0.0
---

# Get-PpacEnvironmentAcpPolicy

## SYNOPSIS
List ACP policies for an environment.

## SYNTAX

```
Get-PpacEnvironmentAcpPolicy [-EnvironmentId] <String> [[-PolicyId] <String>] [-ExpandConnectors]
 [-AsExcelOutput] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Returns advanced connector policies visible to an environment,
including policies inherited from its environment group.

IsEffective shows whether a policy applies to the environment.
An
expanded allowlist view is available when requested.

## EXAMPLES

### EXAMPLE 1
```
Get-PpacEnvironmentAcpPolicy -EnvironmentId "00000000-0000-0000-0000-000000000000"
```

Lists the advanced connector policies for the environment.
It uses -EnvironmentId to select the environment.

### EXAMPLE 2
```
Get-PpacEnvironmentAcpPolicy -EnvironmentId "00000000-0000-0000-0000-000000000000" -PolicyId "11111111-1111-1111-1111-111111111111"
```

Returns a policy by GUID or display name.
It uses -EnvironmentId to select the environment.
It uses -PolicyId to select the policy.

### EXAMPLE 3
```
Get-PpacEnvironmentAcpPolicy -EnvironmentId "00000000-0000-0000-0000-000000000000" -ExpandConnectors
```

Returns one row per allowed connector.
It uses -EnvironmentId to select the environment.
It uses -ExpandConnectors to expand the allowlist.

### EXAMPLE 4
```
Get-PpacEnvironmentAcpPolicy -EnvironmentId "00000000-0000-0000-0000-000000000000" -AsExcelOutput
```

Exports the effective ACP policy to an Excel workbook.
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

### -ExpandConnectors
Returns one row per allowed connector instead of one row per policy.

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

### D365Bap.Tools.PpacEnvironmentAcpPolicy[]
### System.Object[]
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS
