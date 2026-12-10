---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version:
schema: 2.0.0
---

# Invoke-FscmDmfEntityMetadataRefresh

## SYNOPSIS
Refresh all Data Management Framework entity metadata in a Finance and Operations environment.

## SYNTAX

```
Invoke-FscmDmfEntityMetadataRefresh [-EnvironmentId] <String> [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
Invokes the InitializeDataManagement OData action on the DataManagementDefinitionGroups entity, which refreshes all DMF entity metadata in the Finance and Operations environment.
The environment must exist.
A failed request stops with a warning.

## EXAMPLES

### EXAMPLE 1
```
Invoke-FscmDmfEntityMetadataRefresh -EnvironmentId "ContosoEnv"
```

Refreshes all DMF entity metadata in the environment.
It uses -EnvironmentId "ContosoEnv" to select the environment.

## PARAMETERS

### -EnvironmentId
Environment name, environment GUID (PPAC), or LCS environment ID.
Must not be empty.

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Void
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS

[about_d365bap.tools.Fscm]()
