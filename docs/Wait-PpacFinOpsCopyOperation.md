---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version:
schema: 2.0.0
---

# Wait-PpacFinOpsCopyOperation

## SYNOPSIS
Waits for a Finance and Operations copy operation.

## SYNTAX

```
Wait-PpacFinOpsCopyOperation [-EnvironmentId] <String> [-OperationId] <String> [[-TimeoutMinutes] <Int32>]
 [[-PollIntervalSeconds] <Int32>] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Polls one copy operation until it succeeds, fails, or times out.
A timeout stops polling only; the server operation keeps running.

## EXAMPLES

### EXAMPLE 1
```
Wait-PpacFinOpsCopyOperation -EnvironmentId "contoso-sandbox-01" -OperationId "00000000-0000-0000-0000-000000000000" -TimeoutMinutes 240 -PollIntervalSeconds 900
```

Waits up to 240 minutes and checks every 900 seconds.
It uses -EnvironmentId to pick the target environment.
It uses -OperationId to pick the operation to wait for.
It uses -TimeoutMinutes to bound the wait.
It uses -PollIntervalSeconds to set the check interval.

## PARAMETERS

### -EnvironmentId
Target environment.
Accepts a name, PPAC GUID, or LCS id.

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

### -OperationId
Id of the copy operation to wait for, as returned when the copy was started.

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

### -TimeoutMinutes
Minutes to wait for a final state.
Use 0 to wait indefinitely.

Default: 240

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: 240
Accept pipeline input: False
Accept wildcard characters: False
```

### -PollIntervalSeconds
Seconds between status checks.

Default: 900

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: 900
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### D365Bap.Tools.PpacFinOpsCopyOperationWaitResult
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS

[about_d365bap.tools.Operations]()
