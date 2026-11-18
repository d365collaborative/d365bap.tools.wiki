---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# Invoke-UdeDbQuery

## SYNOPSIS
Invokes a SQL query against a UDE database using JIT access credentials.

## SYNTAX

### Cached (Default)
```
Invoke-UdeDbQuery [-Id] <String> [-Query] <String> [[-QueryTimeout] <Int32>] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### Environment
```
Invoke-UdeDbQuery -EnvironmentId <String> [-Role <String>] [-Query] <String> [[-QueryTimeout] <Int32>]
 [-AsExcelOutput] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### Credential
```
Invoke-UdeDbQuery -JitCredential <PSObject> [-Query] <String> [[-QueryTimeout] <Int32>] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Executes SQL with the bundled client using fresh, supplied, or cached JIT credentials.
Fresh and supplied credentials stay in memory and need no CredentialManager or SSMS.

## EXAMPLES

### EXAMPLE 1
```
Invoke-UdeDbQuery -EnvironmentId "dev-environment" -Query "SELECT DB_NAME() AS DatabaseName"
```

Requests temporary Reader access and queries the environment.
It uses -EnvironmentId to request fresh JIT credentials without caching them.
It uses the default -Role Reader.
It executes the SQL in -Query after the JIT propagation wait.
It uses the default -QueryTimeout of 60 seconds.
It leaves -AsExcelOutput disabled by default and returns rows.

### EXAMPLE 2
```
$jit = Get-UdeDbJit -EnvironmentId "dev-environment"
PS C:\> Invoke-UdeDbQuery -JitCredential $jit -Query "SELECT DB_NAME() AS DatabaseName"
```

Reuses temporary credentials without storing them in the SSMS cache.
It uses -EnvironmentId to request the credentials.
It passes -JitCredential directly from Get-UdeDbJit.
It uses the default -Role Reader when requesting the credentials.
It executes the SQL in -Query.
It uses the default -QueryTimeout of 60 seconds.
It leaves -AsExcelOutput disabled by default and returns rows.

### EXAMPLE 3
```
Invoke-UdeDbQuery -Id "dev-reader" -Query "SELECT TOP (10) name FROM sys.tables ORDER BY name"
```

Runs a query with cached Reader credentials.
It uses -Id to select the cached credentials.
It uses the cached role; -Role defaults to Reader for fresh access.
It executes the SQL in -Query and returns one object per row.
It uses the default -QueryTimeout of 60 seconds.
It leaves -AsExcelOutput disabled by default and returns rows.

### EXAMPLE 4
```
Invoke-UdeDbQuery -Id "dev-writer" -Query "UPDATE dbo.MyTable SET MyColumn = 1 WHERE Id = 42"
```

Updates rows with cached Writer credentials.
It uses -Id to select the cached credentials.
It uses the cached role; -Role defaults to Reader for fresh access.
It executes -Query and returns RowsAffected when no rows are returned.
It uses the default -QueryTimeout of 60 seconds.
It leaves -AsExcelOutput disabled by default and returns the result.

### EXAMPLE 5
```
Get-UdeDbJitCache -Id "dev-reader" | Invoke-UdeDbQuery -Query "SELECT * FROM dbo.MyTable" -AsExcelOutput
```

Exports query results to Excel.
It uses -Id from the piped cache entry to select credentials.
It uses the cached role; -Role defaults to Reader for fresh access.
It executes the SQL in -Query.
It uses the default -QueryTimeout of 60 seconds.
It enables -AsExcelOutput to write all result properties to Excel.

## PARAMETERS

### -Id
Cached JIT credential ID.
Wildcards must match exactly one entry.

```yaml
Type: String
Parameter Sets: Cached
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -EnvironmentId
Environment name or GUID for fresh JIT access, without caching credentials.
Supports wildcards.

```yaml
Type: String
Parameter Sets: Environment
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Role
JIT access role for fresh credentials.
Writer permits data changes.

Default: Reader.

```yaml
Type: String
Parameter Sets: Environment
Aliases:

Required: False
Position: Named
Default value: Reader
Accept pipeline input: False
Accept wildcard characters: False
```

### -JitCredential
Credential object from Get-UdeDbJit.
Used in memory without CredentialManager.

```yaml
Type: PSObject
Parameter Sets: Credential
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Query
The SQL query to execute against the environment database.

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

### -QueryTimeout
The time in seconds to wait for the query to execute before timing out.

Defaults to 60.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: 60
Accept pipeline input: False
Accept wildcard characters: False
```

### -AsExcelOutput
Exports all result properties to an Excel file instead of returning rows.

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

### System.Management.Automation.PSObject[]
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
