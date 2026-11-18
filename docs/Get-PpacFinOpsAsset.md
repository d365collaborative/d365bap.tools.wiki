---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell
schema: 2.0.0
---

# Get-PpacFinOpsAsset

## SYNOPSIS
Downloads FinOps assets for any build.

## SYNTAX

### ByBuild (Default)
```
Get-PpacFinOpsAsset [[-AppVersion] <String>] [[-Build] <String>] [[-Asset] <String[]>] [[-Kind] <String>]
 [-Download] [[-Path] <String>] [-Force] [[-OutputPath] <String>] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### ByEnvironment
```
Get-PpacFinOpsAsset [[-AppVersion] <String>] [[-Build] <String>] [[-Asset] <String[]>] [[-Kind] <String>]
 [-Download] [[-Path] <String>] [-Force] [-EnvironmentId] <String> [[-OutputPath] <String>] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Resolves and downloads NuGet packages, developer files and VHD images.
Any published version can be selected.

## EXAMPLES

### EXAMPLE 1
```
Get-PpacFinOpsAsset -Build "10.0.2790.46"
```

Resolves download URLs for that build.
It selects the version with -Build.
It keeps downloads under the default -Path.

### EXAMPLE 2
```
Get-PpacFinOpsBuild -Latest | Get-PpacFinOpsAsset -Kind NuGet -Download
```

Downloads all NuGet packages of the newest build.
It takes the newest build with -Latest.
It keeps only the -Kind NuGet packages.
It downloads the files with -Download.
It keeps downloads under the default -Path.

### EXAMPLE 3
```
Get-PpacFinOpsAsset -Build "10.0.49" -Kind DeveloperFile | Where-Object { $_.Asset -eq 'SystemMetadata' } | Get-PpacFinOpsAsset -Download
```

Downloads the system metadata of that track.
It selects the track with -Build.
It keeps only the -Kind DeveloperFile files.
It filters to the SystemMetadata asset.
It downloads the files with -Download.
It keeps downloads under the default -Path.

### EXAMPLE 4
```
Get-PpacFinOpsAsset -Build "10.0.2790.46" -Asset Vhd -Download
```

Downloads the VHD image parts.
It selects the version with -Build.
It keeps only -Asset Vhd.
It downloads the files with -Download.
It keeps downloads under the default -Path.

### EXAMPLE 5
```
Get-PpacFinOpsAsset -Build "10.0.2790.46" -Kind NuGet -Download -OutputPath "C:\tmp\D365"
```

Downloads NuGet files, extracting under C:\tmp\D365.
It selects the version with -Build.
It keeps only the -Kind NuGet packages.
It downloads the files with -Download.
It extracts under -OutputPath C:\tmp\D365.
It keeps downloads under the default -Path.

### EXAMPLE 6
```
Get-PpacFinOpsAsset -Build "10.0.2790.46" -AsExcelOutput
```

Resolves download URLs for that build into an Excel file.
It selects the version with -Build.
It writes an Excel file with -AsExcelOutput.
It keeps downloads under the default -Path.

### EXAMPLE 7
```
Get-PpacFinOpsAsset -EnvironmentId "es-ude-motz-01"
```

Resolves download URLs for the provisioned build of that environment.
It uses the environment build with -EnvironmentId.
It keeps downloads under the default -Path.

### EXAMPLE 8
```
Get-PpacFinOpsAsset -EnvironmentId "es-ude-motz-01" -Build "10.0.2790.46"
```

Resolves download URLs for the specified build using that environment for authentication.
It selects the version with -Build.
It authenticates with -EnvironmentId.
It keeps downloads under the default -Path.

## PARAMETERS

### -AppVersion
Track selector.
Omitted: from -Build, else newest.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Build
Full build or track.
Uses newest when no environment is selected.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -Asset
Names to download; "*" selects everything including VHD.

Default: "*".

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: *
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: True
```

### -Kind
Kind to keep: NuGet, DeveloperFile or Vhd.

Default: "*".

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: *
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: True
```

### -Download
Download the files instead of only resolving URLs.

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

### -Path
Target folder with a subfolder per build.

Default: C:\Temp\d365bap.tools\PpacFinOpsAssets

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: C:\Temp\d365bap.tools\PpacFinOpsAssets
Accept pipeline input: False
Accept wildcard characters: False
```

### -Force
Re-download files and re-extract folders.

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

### -EnvironmentId
Authentication environment.
Without a build or track, uses its provisioned build.

```yaml
Type: String
Parameter Sets: ByEnvironment
Aliases: PpacEnvId

Required: True
Position: 6
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -OutputPath
Custom extraction root.
Build and asset folders are appended.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -AsExcelOutput
Instructs the cmdlet to output the results as an Excel file.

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

### D365Bap.Tools.PpacFinOpsAsset[]
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
