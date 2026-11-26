---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# Invoke-PpePublishAllCustomizations

## SYNOPSIS
Publishes all customizations in a Dataverse environment.

## SYNTAX

```
Invoke-PpePublishAllCustomizations [-EnvironmentId] <String> [-ShowProgress]
 [-ProgressAction <ActionPreference>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Waits for publishing to finish.
With progress enabled, it reports the publish job ID and status.

## EXAMPLES

### EXAMPLE 1
```
Invoke-PpePublishAllCustomizations -EnvironmentId 'Contoso Demo' -ShowProgress
```

It uses -EnvironmentId to select Contoso Demo.
It uses -ShowProgress to display the job status while publishing.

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

### -ShowProgress
Shows the job ID and polls its status every 15 seconds for up to 60 minutes.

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

### System.Void
## NOTES

## RELATED LINKS
