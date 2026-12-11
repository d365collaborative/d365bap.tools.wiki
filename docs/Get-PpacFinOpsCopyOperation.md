---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version:
schema: 2.0.0
---

# Get-PpacFinOpsCopyOperation

## SYNOPSIS
Gets Finance and Operations copy operations.

## SYNTAX

### List (Default)
```
Get-PpacFinOpsCopyOperation -EnvironmentId <String> [-AsExcelOutput] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

### ById
```
Get-PpacFinOpsCopyOperation -EnvironmentId <String> -OperationId <String> [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Reads one copy operation for a target environment through the Power Platform API
and flattens the stage statuses.
When no operation id is given, the copy
operation history of the environment is listed instead.

## EXAMPLES

### EXAMPLE 1
```
Get-PpacFinOpsCopyOperation -EnvironmentId "contoso-sandbox-01" -OperationId "00000000-0000-0000-0000-000000000000"
```

Returns the status of one copy operation.
It uses -EnvironmentId to pick the target environment.
It uses -OperationId to pick the operation to read.

### EXAMPLE 2
```
Get-PpacFinOpsCopyOperation -EnvironmentId "contoso-sandbox-01"
```

Lists the copy operation history of the environment, newest first.
It uses -EnvironmentId to pick the target environment.
It omits -OperationId to list every copy operation.

### EXAMPLE 3
```
Get-PpacFinOpsCopyOperation -EnvironmentId "contoso-sandbox-01" -AsExcelOutput
```

Exports the copy operation history to an Excel file.
It uses -EnvironmentId to pick the target environment.
It omits -OperationId to export every copy operation.
It uses -AsExcelOutput to open the results in Excel.

## PARAMETERS

### -EnvironmentId
Target environment.
Accepts a name, PPAC GUID, or LCS id.

```yaml
Type: String
Parameter Sets: (All)
Aliases: PpacEnvId

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -OperationId
Id of the copy operation to read.
When omitted, the operation history is listed.

```yaml
Type: String
Parameter Sets: ById
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -AsExcelOutput
Instructs the function to export the results to an Excel file.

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

### D365Bap.Tools.PpacFinOpsCopyOperation[]
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS

[about_d365bap.tools.Operations]()
