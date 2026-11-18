---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# New-UnifiedEnvironmentV2

## SYNOPSIS
Deploy a Unified environment via the Power Platform SDK.

## SYNTAX

```
New-UnifiedEnvironmentV2 [-Type] <String> [-Name] <String> [[-CustomDomainName] <String>] [-Location] <String>
 [[-Template] <String>] [[-Language] <String>] [[-Currency] <String>] [-NoDemoDb] [[-Version] <Version>]
 [[-SecurityGroup] <String>] [[-EnvironmentGroup] <String>] [[-PostProvisionDelaySeconds] <Int32>]
 [[-ReadyStateTimeoutMinutes] <Int32>] [-WaitForCompletion] [-EarlyRelease]
 [-ProgressAction <ActionPreference>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Deploys a Finance and Operations Unified environment (UDE or USE) through the bundled
Power Platform SDK instead of the legacy Business App Platform endpoint.

Input is validated against the provisioning cache before anything is sent.

## EXAMPLES

### EXAMPLE 1
```
New-UnifiedEnvironmentV2 -Type "UDE" -Name "MyUdeEnv" -Location "europe"
```

Creates a Unified Developer Environment with all optional settings left at their defaults.
It creates a sandbox with developer tools, because -Type is "UDE".
It shows "MyUdeEnv" as the display name in PPAC, from -Name.
It deploys to the "europe" region given by -Location.
It uses the default -Template, D365_DeveloperEdition.
It uses the tenant default language, because -Language is omitted.
It uses the tenant default currency, because -Currency is omitted.
It lets Power Platform assign a domain, because -CustomDomainName is omitted.
It installs the latest version, because -Version is omitted.
It includes a demo database, because -NoDemoDb is not set.
It does not restrict access, because -SecurityGroup is omitted.
It waits 60 seconds after the environment is ready (-PostProvisionDelaySeconds).
It waits up to 60 minutes for the Ready state (-ReadyStateTimeoutMinutes).

### EXAMPLE 2
```
New-UnifiedEnvironmentV2 -Type "UDE" -Name "MyUdeEnv" -Location "europe" -CustomDomainName "myudeenv"
```

Creates a Unified Developer Environment with a custom domain name.
It creates a sandbox with developer tools, because -Type is "UDE".
It shows "MyUdeEnv" as the display name in PPAC, from -Name.
It deploys to the "europe" region given by -Location.
It uses "myudeenv" in the environment URLs, from -CustomDomainName.
It uses the default -Template, D365_DeveloperEdition.
It uses the tenant default language, because -Language is omitted.
It uses the tenant default currency, because -Currency is omitted.
It waits 60 seconds after the environment is ready (-PostProvisionDelaySeconds).
It waits up to 60 minutes for the Ready state (-ReadyStateTimeoutMinutes).

### EXAMPLE 3
```
New-UnifiedEnvironmentV2 -Type "UDE" -Name "MyUdeEnv" -Location "europe" -Version "10.0.44" -WhatIf
```

Shows the resolved provisioning payload without creating anything.
It previews a sandbox with developer tools, because -Type is "UDE".
It previews "MyUdeEnv" as the display name, from -Name.
It previews the "europe" region given by -Location.
It would install Finance and Operations 10.0.44, from -Version.
It only shows the payload and creates nothing, because of -WhatIf.
It shows the default -Template, D365_DeveloperEdition.
It shows the tenant default language, because -Language is omitted.
It shows the tenant default currency, because -Currency is omitted.
It shows no domain, so Power Platform would assign one (-CustomDomainName).
It would pause 60 seconds after it is ready (-PostProvisionDelaySeconds).
It would wait up to 60 minutes for the Ready state (-ReadyStateTimeoutMinutes).

## PARAMETERS

### -Type
UDE (sandbox with developer tools) or USE (sandbox without developer tools).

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

### -Name
Name of the new environment as it will be displayed in Power Platform Admin Center (PPAC).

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

### -CustomDomainName
Lowercase domain prefix, e.g.
"demo-time".
When omitted, Power Platform assigns one.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Location
Deployment location, e.g.
"europe".
Tab completion lists the available locations.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Template
UDE needs D365_DeveloperEdition, USE a D365_FinOps* template.
Default: D365_DeveloperEdition

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: D365_DeveloperEdition
Accept pipeline input: False
Accept wildcard characters: False
```

### -Language
Base language as locale id (e.g.
1033) or name.
When omitted, the tenant default is used.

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

### -Currency
Currency code, e.g.
"DKK".
When omitted, the tenant default currency is used.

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

### -NoDemoDb
Instructs the cmdlet to create the environment without a demo database.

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

### -Version
The version of the Finance and Operations application to be installed in the new environment.

```yaml
Type: Version
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -SecurityGroup
Entra Groups security group to restrict access to the new environment.

```yaml
Type: String
Parameter Sets: (All)
Aliases: EntraGroup

Required: False
Position: 9
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -EnvironmentGroup
ID or display name of the environment group.
Makes the environment a managed environment.

```yaml
Type: String
Parameter Sets: (All)
Aliases: EnvironmentGroupId, EnvironmentGroupName

Required: False
Position: 10
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PostProvisionDelaySeconds
Extra wait in seconds after the environment is ready, before package install.
Default: 60

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: 60
Accept pipeline input: False
Accept wildcard characters: False
```

### -ReadyStateTimeoutMinutes
Maximum minutes to wait for the environment to reach state Ready.
Default: 60

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: 60
Accept pipeline input: False
Accept wildcard characters: False
```

### -WaitForCompletion
Instructs the cmdlet to wait until the final provisioning app installation is completed.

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

### -EarlyRelease
Creates the environment in the early release cycle.
Not all locations support this.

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

## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
