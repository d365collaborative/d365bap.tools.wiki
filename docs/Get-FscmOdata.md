---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment?tabs=PowerShell
https://learn.microsoft.com/en-us/power-platform/admin/programmability-authentication-v2?tabs=powershell%2Cpowershell-interactive%2Cpowershell-confidential
schema: 2.0.0
---

# Get-FscmOdata

## SYNOPSIS
Queries a Finance and Operations OData entity.

## SYNTAX

### Default (Default)
```
Get-FscmOdata -EnvironmentId <String> -Entity <String> [-ODataQuery <String>] [-CrossCompany] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### NextLink
```
Get-FscmOdata -EnvironmentId <String> -Entity <String> [-ODataQuery <String>] [-CrossCompany]
 [-TraverseNextLink] [-ThrottleSeed <Int32>] [-AsExcelOutput] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
Sends a GET request to the Finance and Operations OData endpoint and returns the
matching records.
Handles authentication, query filters, cross-company access,
nextLink pagination, and automatic retries for throttled requests.

## EXAMPLES

### EXAMPLE 1
```
Get-FscmOdata -EnvironmentId "ContosoEnv" -Entity "SysAADClients"
```

Retrieves every record from one OData entity.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Entity to select the "SysAADClients" entity set.

### EXAMPLE 2
```
Get-FscmOdata -EnvironmentId "ContosoEnv" -Entity "SystemUsers" -ODataQuery "`$filter=IsActive eq true"
```

Retrieves only active system users through a query filter.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Entity to select the "SystemUsers" entity set.
It uses -ODataQuery to send the filter expression.

### EXAMPLE 3
```
Get-FscmOdata -EnvironmentId "ContosoEnv" -Entity "SystemUsers" -CrossCompany
```

Retrieves system users across all legal entities.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Entity to select the "SystemUsers" entity set.
It uses -CrossCompany to include every legal entity.

### EXAMPLE 4
```
Get-FscmOdata -EnvironmentId "ContosoEnv" -Entity "SysAADClients" -TraverseNextLink
```

Follows pagination links until every page is returned.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Entity to select the "SysAADClients" entity set.
It uses -TraverseNextLink to request all pages.

### EXAMPLE 5
```
Get-FscmOdata -EnvironmentId "ContosoEnv" -Entity "SysAADClients" -TraverseNextLink -ThrottleSeed 3
```

Pauses between pages to reduce the risk of throttling.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Entity to select the "SysAADClients" entity set.
It uses -TraverseNextLink to request all pages.
It uses -ThrottleSeed 3 to wait up to three seconds between pages.

### EXAMPLE 6
```
Get-FscmOdata -EnvironmentId "ContosoEnv" -Entity "SysAADClients" -AsExcelOutput
```

Exports every retrieved record to an Excel file.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Entity to select the "SysAADClients" entity set.
It uses -AsExcelOutput to write the records to a workbook.

## PARAMETERS

### -EnvironmentId
Environment name, environment GUID (PPAC), or LCS environment ID.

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

### -Entity
The OData entity collection name to query, e.g.
"SysAADClients".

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

### -ODataQuery
Optional query string without the leading "?", e.g.
'$filter=IsActive eq true'.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -CrossCompany
Adds "cross-company=true" so records from all legal entities are returned.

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

### -TraverseNextLink
Follows "@odata.nextLink" pagination and accumulates every page in the result.

```yaml
Type: SwitchParameter
Parameter Sets: NextLink
Aliases:

Required: True
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -ThrottleSeed
Random delay in seconds, between 1 and this value, after each page request.

```yaml
Type: Int32
Parameter Sets: NextLink
Aliases:

Required: False
Position: Named
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -AsExcelOutput
Exports the retrieved records to an Excel file instead of the pipeline.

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
