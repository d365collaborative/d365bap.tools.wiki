---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# Get-PpeOperation

## SYNOPSIS
Retrieves a Dataverse operation by ID.

## SYNTAX

```
Get-PpeOperation [-EnvironmentId] <String> [-OperationId] <Guid> [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
Returns the current state, status, timestamps, and any message from the operation.

## EXAMPLES

### EXAMPLE 1
```
Get-PpeOperation -EnvironmentId 'Contoso Demo' -OperationId 'aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee'
```

It uses -EnvironmentId to select Contoso Demo.
It uses -OperationId to look up the operation.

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

### -OperationId
The Dataverse operation ID, such as the ID returned by Import-PpeSolution.

```yaml
Type: Guid
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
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
