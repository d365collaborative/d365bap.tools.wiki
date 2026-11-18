---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# Install-UdeModel

## SYNOPSIS
Installs or exports UDE models from a package.

## SYNTAX

### Install (Default)
```
Install-UdeModel -Path <String> [-Force] [-AsExcelOutput] [-ProgressAction <ActionPreference>] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

### Export
```
Install-UdeModel -Path <String> [-AsExcelOutput] -OutputPath <String> [-ExportOnly]
 [-ProgressAction <ActionPreference>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Installs package modules into active metadata or exports them to a
folder.
Reports the platform of each model against the environment.

## EXAMPLES

### EXAMPLE 1
```
Install-UdeModel -Path "C:\Temp\Package.zip"
```

Installs package modules into active metadata.
It uses -Path to select the package to install.
It skips newer modules and installs the rest.

### EXAMPLE 2
```
Install-UdeModel -Path "C:\Temp\Package" -Force
```

Installs all modules including newer ones.
It uses -Path to select the package to install.
It uses -Force to install newer modules as well.

### EXAMPLE 3
```
Install-UdeModel -Path "C:\Temp\Package.zip" -AsExcelOutput
```

Installs modules and writes the results to Excel.
It uses -Path to select the package to install.
It uses -AsExcelOutput to export the results.

### EXAMPLE 4
```
Install-UdeModel -Path "C:\Temp\Package.zip" -ExportOnly -OutputPath "C:\Temp\Out"
```

Exports package modules to the output folder.
It uses -Path to select the package to export.
It uses -ExportOnly to export instead of installing.
It uses -OutputPath to select the export folder.

## PARAMETERS

### -Path
Package zip or directory to install.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Force
Installs newer modules instead of skipping them.

```yaml
Type: SwitchParameter
Parameter Sets: Install
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -AsExcelOutput
Exports results to Excel instead of returning rows.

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

### -OutputPath
Folder to export the models to.

```yaml
Type: String
Parameter Sets: Export
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ExportOnly
Exports models instead of installing them.

```yaml
Type: SwitchParameter
Parameter Sets: Export
Aliases:

Required: True
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### D365Bap.Tools.UdeModelInstall[]
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
