---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# Import-PpeSolution

## SYNOPSIS
Imports a managed solution ZIP into Dataverse and waits for completion.

## SYNTAX

```
Import-PpeSolution [-EnvironmentId] <String> [-Path] <String> [[-PollIntervalSeconds] <Int32>]
 [[-TimeoutMinutes] <Int32>] [-PublishAndWait] [-ShowProgress] [-Silent] [-ProgressAction <ActionPreference>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Skips the import when the same or a newer managed version is installed.
Waits for active solution imports before submitting a new one, then verifies
the installed version.
Managed components are published during import.

## EXAMPLES

### EXAMPLE 1
```
Import-PpeSolution -EnvironmentId 'Contoso Demo' -Path '.\ContosoDemo_1_0_0_0_managed.zip' -PublishAndWait
```

It targets Contoso Demo using -EnvironmentId.
It reads the managed ZIP specified by -Path.
It checks every 15 seconds by default when -PollIntervalSeconds is omitted.
It waits up to 60 minutes by default when -TimeoutMinutes is omitted.
It publishes all customizations and waits using -PublishAndWait.
It reports each job's start and result by default when -ShowProgress is omitted.
It displays status messages by default when -Silent is omitted.

## PARAMETERS

### -EnvironmentId
The environment name or ID accepted by Get-BapEnvironment.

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

### -Path
The literal path to the managed solution ZIP.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PollIntervalSeconds
Seconds between status checks.
Default: 15

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: 15
Accept pipeline input: False
Accept wildcard characters: False
```

### -TimeoutMinutes
Maximum minutes to wait for import, version checks, and optional publishing.
Default: 60

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: 60
Accept pipeline input: False
Accept wildcard characters: False
```

### -PublishAndWait
Publishes all customizations and waits after a successful import.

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

### -ShowProgress
Displays status on each poll in addition to the start and end of each job.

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

### -Silent
Suppresses status messages, including progress.
The result and errors remain.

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

### System.Management.Automation.PSObject
## NOTES

## RELATED LINKS
