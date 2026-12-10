---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version:
schema: 2.0.0
---

# Invoke-FscmOdataAction

## SYNOPSIS
Invokes an OData action in Finance and Supply Chain Management (FSCM).

## SYNTAX

```
Invoke-FscmOdataAction [-EnvironmentId] <String> [-Entity] <String> [-Name] <String> [[-EntityKey] <String>]
 [[-Parameters] <Hashtable>] [[-Payload] <String>] [-CrossCompany] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
Posts to the FSCM OData endpoint (/data) and returns the action result.
The binding and argument namespace come from live metadata.
A missing environment stops with an error; a non-2xx response stops with a warning.

## EXAMPLES

### EXAMPLE 1
```
Invoke-FscmOdataAction -EnvironmentId "ContosoEnv" -Entity "DataManagementEntities" -Name "GetApplicationBuildVersion"
```

Calls GetApplicationBuildVersion on the DataManagementEntities entity set with no input.
It uses -EnvironmentId to select the target environment.
It uses -Entity to select the entity set.
It uses -Name to select the action.

### EXAMPLE 2
```
(Invoke-FscmOdataAction -EnvironmentId "ContosoEnv" -Entity "DataManagementEntity" -Name "GetPlatformBuildVersion").value
```

Calls GetPlatformBuildVersion and reads the version from the OData wrapper.
It uses -EnvironmentId to select the target environment.
It uses -Entity to accept the entity Name instead of the set name.
It uses -Name to select the action.

### EXAMPLE 3
```
Invoke-FscmOdataAction -EnvironmentId "ContosoEnv" -Entity "DataManagementDefinitionGroups" -Name "GetExecutionSummaryPageUrl" -Parameters @{ executionId = "ABC123" }
```

It uses -EnvironmentId to select the target environment.
It uses -Entity to select the entity set.
It uses -Name to select the action.
It uses -Parameters to send executionId as a hashtable.

### EXAMPLE 4
```
Invoke-FscmOdataAction -EnvironmentId "ContosoEnv" -Entity "DataManagementDefinitionGroups" -Name "GetExecutionSummaryPageUrl" -Payload '{"executionId":"ABC123"}'
```

It uses -EnvironmentId to select the target environment.
It uses -Entity to select the entity set.
It uses -Name to select the action.
It uses -Payload to send the JSON body unchanged.

## PARAMETERS

### -EnvironmentId
Environment name, GUID, or LCS id to target.
Stops with an error when nothing matches.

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

### -Entity
OData entity Name or EntitySetName, e.g.
DataManagementEntity.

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

### -Name
OData action Name to invoke, e.g.
GetApplicationBuildVersion.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -EntityKey
Entity instance key, e.g.
DataAreaId='USMF'.
Ignored for entity-set actions.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Parameters
Action input as a hashtable; cannot be combined with Payload.

```yaml
Type: Hashtable
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Payload
Raw JSON body, e.g.
'{"executionId":"ABC123"}'.
Cannot be combined with Parameters.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -CrossCompany
Append cross-company=true so the action runs across legal entities.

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
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS

[about_d365bap.tools.Fscm]()
