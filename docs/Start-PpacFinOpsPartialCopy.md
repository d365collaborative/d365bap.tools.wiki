---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version:
schema: 2.0.0
---

# Start-PpacFinOpsPartialCopy

## SYNOPSIS
Starts a Finance and Operations partial copy.

## SYNTAX

```
Start-PpacFinOpsPartialCopy [-SourceEnvironmentId] <String> [-TargetEnvironmentId] <String>
 [[-RetentionDays] <Int32>] [-ProgressAction <ActionPreference>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Starts a partial copy into a target sandbox and keeps only recent transactions.
The target environment is overwritten.

## EXAMPLES

### EXAMPLE 1
```
Start-PpacFinOpsPartialCopy -SourceEnvironmentId "contoso-source-01" -TargetEnvironmentId "contoso-target-01" -RetentionDays 30
```

Starts a partial copy and keeps 30 days of transactions.
It uses -SourceEnvironmentId to pick the environment to copy from.
It uses -TargetEnvironmentId to pick the sandbox to overwrite.
It uses -RetentionDays to keep the last 30 days of transactions.

### EXAMPLE 2
```
Start-PpacFinOpsPartialCopy -SourceEnvironmentId "contoso-source-01" -TargetEnvironmentId "contoso-target-01" -RetentionDays 7 -WhatIf
```

Previews the copy without starting it.
It uses -SourceEnvironmentId to pick the environment to copy from.
It uses -TargetEnvironmentId to pick the sandbox to overwrite.
It uses -RetentionDays to keep the last 7 days of transactions.
It uses -WhatIf to show the action instead of running it.

## PARAMETERS

### -SourceEnvironmentId
Environment to copy from.
Accepts a name, PPAC GUID, or LCS id.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -TargetEnvironmentId
Sandbox environment to overwrite.
Accepts a name, PPAC GUID, or LCS id.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -RetentionDays
Days of the most recent transaction data to keep.
Valid values are 1 to 365.

Default: 30

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: 30
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### D365Bap.Tools.PpacFinOpsCopyOperation
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS

[about_d365bap.tools.Operations]()
