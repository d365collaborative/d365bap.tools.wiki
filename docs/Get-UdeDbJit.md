---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# Get-UdeDbJit

## SYNOPSIS
Requests temporary SQL credentials for one unified environment.

## SYNTAX

```
Get-UdeDbJit [-EnvironmentId] <String> [[-WhitelistIp] <String>] [[-Role] <String>] [[-Reason] <String>]
 [[-WaitSeconds] <Int32>] [-AsExcelOutput] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Requests JIT SQL access from Dataverse and waits for backend propagation.
Credentials are returned in memory.
Nothing is stored in CredentialManager or the SSMS cache.

## EXAMPLES

### EXAMPLE 1
```
$jit = Get-UdeDbJit -EnvironmentId "dev-environment"
```

Requests temporary read access without caching credentials.
It uses -EnvironmentId to select exactly one environment.
It uses the default -WhitelistIp to discover the public IP.
It uses the default -Role Reader.
It uses the default -Reason Administrative access via d365bap.tools.
It uses the default -WaitSeconds 60 for backend propagation.
It leaves -AsExcelOutput disabled by default and returns credentials in memory.

### EXAMPLE 2
```
Get-UdeDbJit -EnvironmentId "dev-environment" -Role Writer -WhitelistIp "203.0.113.10" -Reason "Approved migration" -WaitSeconds 0
```

Requests write access with explicit firewall and audit settings.
It uses -EnvironmentId to select exactly one environment.
It uses -Role Writer to allow data changes.
It uses -WhitelistIp to allow the specified IP.
It uses -Reason for the access audit record.
It uses -WaitSeconds 0; the caller must allow propagation before connecting.
It leaves -AsExcelOutput disabled by default and returns credentials in memory.

## PARAMETERS

### -EnvironmentId
Environment name or GUID.
Wildcards must match exactly one unified environment.

```yaml
Type: String
Parameter Sets: (All)
Aliases: PpacEnvId

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -WhitelistIp
SQL firewall IP, range, or CIDR.
Loopback discovers the public IP.

Default: 127.0.0.1.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: 127.0.0.1
Accept pipeline input: False
Accept wildcard characters: False
```

### -Role
SQL access role.
Writer permits data changes.

Default: Reader.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: Reader
Accept pipeline input: False
Accept wildcard characters: False
```

### -Reason
Audit reason for requesting SQL access.

Default: Administrative access via d365bap.tools.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: Administrative access via d365bap.tools
Accept pipeline input: False
Accept wildcard characters: False
```

### -WaitSeconds
Propagation wait in seconds before returning credentials.
Zero skips the wait.

Default: 60.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: 60
Accept pipeline input: False
Accept wildcard characters: False
```

### -AsExcelOutput
Exports credentials, including the password, to Excel instead of returning them in memory.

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

### D365Bap.Tools.UdeDatabaseJit[]
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
