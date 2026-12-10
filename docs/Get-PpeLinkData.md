---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# Get-PpeLinkData

## SYNOPSIS
Get configured Fabric and data lake links for a Power Platform environment.

## SYNTAX

```
Get-PpeLinkData [-EnvironmentId] <String> [[-LinkType] <String>] [-ExpandLakehouse] [-IncludeManaged]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Lists configured links with their destination identifiers and sync settings.

Fabric links resolve the workspace display name when the Fabric API is available.

## EXAMPLES

### EXAMPLE 1
```
Get-PpeLinkData -EnvironmentId "ContosoEnv"
```

Lists the configured links in the environment.
It uses -EnvironmentId to select the "ContosoEnv" environment.

### EXAMPLE 2
```
Get-PpeLinkData -EnvironmentId "ContosoEnv" -LinkType Fabric
```

Lists only Fabric links.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -LinkType to filter the links.

### EXAMPLE 3
```
Get-PpeLinkData -EnvironmentId "ContosoEnv" -ExpandLakehouse
```

Resolves Fabric names for the configured links.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -ExpandLakehouse to read the workspace and lakehouse metadata.

## PARAMETERS

### -EnvironmentId
Environment name, environment GUID (PPAC), or LCS environment ID.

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

### -LinkType
Limits the results to Fabric, data lake, or managed links.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ExpandLakehouse
Resolves the Fabric lakehouse name and the OneLake tables path.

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

### -IncludeManaged
Includes managed profiles that Maker hides.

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

### D365Bap.Tools.PpeLinkData
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
