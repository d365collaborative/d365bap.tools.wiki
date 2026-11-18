---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/rest/api/power-platform/environmentmanagement/environments/list-environments-for-user
schema: 2.0.0
---

# Get-PpacEnvironment

## SYNOPSIS
Retrieves environments through the Power Platform API.

## SYNTAX

```
Get-PpacEnvironment [[-EnvironmentId] <String>] [-AsExcelOutput] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
Lists environments by GUID or wildcard through paged discovery.
Discovery needs the Power Platform Administrator role and a token
covering that API area, else it warns and yields nothing.
See
Get-BapEnvironment.

## EXAMPLES

### EXAMPLE 1
```
Get-PpacEnvironment
```

Lists environments accessible to the current identity.

### EXAMPLE 2
```
Get-PpacEnvironment -EnvironmentId "00000000-0000-0000-0000-000000000000"
```

Retrieves the environment directly by GUID.
It uses -EnvironmentId to avoid a tenant-wide discovery request.

### EXAMPLE 3
```
Get-PpacEnvironment -EnvironmentId "*Demo*" -AsExcelOutput
```

Exports environments whose names match the filter.
It uses -EnvironmentId to filter names.
It uses -AsExcelOutput to write a workbook.

## PARAMETERS

### -EnvironmentId
Environment GUID or display name wildcard.
GUIDs use a direct request.

Default: *

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: *
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: True
```

### -AsExcelOutput
Exports matching environments to an Excel workbook.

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

### D365Bap.Tools.PpacEnvironment[]
### System.Object[]
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS

[https://learn.microsoft.com/en-us/rest/api/power-platform/environmentmanagement/environments/list-environments-for-user](https://learn.microsoft.com/en-us/rest/api/power-platform/environmentmanagement/environments/list-environments-for-user)

[https://learn.microsoft.com/en-us/power-platform/admin/programmability-authentication-v2](https://learn.microsoft.com/en-us/power-platform/admin/programmability-authentication-v2)
