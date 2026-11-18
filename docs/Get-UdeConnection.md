---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# Get-UdeConnection

## SYNOPSIS
Gets the active UDE connection details from the CRM Developer Toolkit.

## SYNTAX

```
Get-UdeConnection [[-Path] <String>] [-AsExcelOutput] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Reads the Visual Studio CRM Developer Toolkit config and returns the active User Development Environment connection details for the current toolkit session.

## EXAMPLES

### EXAMPLE 1
```
Get-UdeConnection
```

Gets the active UDE connection details.
It uses the default -Path $env:APPDATA\Microsoft\CRMDeveloperToolKit.
It does not use -AsExcelOutput, so results go to the console.

## PARAMETERS

### -Path
The path to the UDE configuration folder.

Default: $env:APPDATA\Microsoft\CRMDeveloperToolKit

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: "$env:APPDATA\Microsoft\CRMDeveloperToolKit"
Accept pipeline input: False
Accept wildcard characters: False
```

### -AsExcelOutput
Outputs all details to an Excel file, including hidden properties.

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

### D365Bap.Tools.UdeConnection[]
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
