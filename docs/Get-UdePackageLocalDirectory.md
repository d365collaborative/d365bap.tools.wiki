---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# Get-UdePackageLocalDirectory

## SYNOPSIS
Gets local UDE PackagesLocalDirectory paths

## SYNTAX

```
Get-UdePackageLocalDirectory [[-Version] <String>] [-AsExcelOutput] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
Finds installed package folders under the local Dynamics 365 developer folder.
Returns each PackagesLocalDirectory path, sorted ascending, with AppVersion from the cached FinOps catalog.

## EXAMPLES

### EXAMPLE 1
```
Get-UdePackageLocalDirectory
```

Lists all local PackagesLocalDirectory paths.
It will use the default -Version '*' for installed versions.
It will include only versions where PackagesLocalDirectory exists.

### EXAMPLE 2
```
Get-UdePackageLocalDirectory -Version '10.0.2345*'
```

Lists matching PackagesLocalDirectory paths.
It will use -Version '10.0.2345*' to filter the installed versions.
It will support wildcards in -Version.

### EXAMPLE 3
```
Get-UdePackageLocalDirectory -AsExcelOutput
```

Lists all local PackagesLocalDirectory paths into an Excel file.
It will use the default -Version '*' for the local versions.
It will use -AsExcelOutput to write the result to an Excel file.

## PARAMETERS

### -Version
Packages version or AppVersion (PackagesVersion) label.
Supports wildcards.

Default: '*'.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: *
Accept pipeline input: False
Accept wildcard characters: True
```

### -AsExcelOutput
Instruct the cmdlet to output all details directly to an Excel file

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

### D365Bap.Tools.UdePackageLocalDirectory[]
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
