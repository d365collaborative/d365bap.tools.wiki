---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# Get-PpeOdata

## SYNOPSIS
Queries a Dataverse OData entity from Power Platform.

## SYNTAX

### Default (Default)
```
Get-PpeOdata -EnvironmentId <String> -Entity <String> [-ODataQuery <String>] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### NextLink
```
Get-PpeOdata -EnvironmentId <String> -Entity <String> [-ODataQuery <String>] [-TraverseNextLink]
 [-ThrottleSeed <Int32>] [-AsExcelOutput] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Sends a GET request to the Dataverse Web API OData endpoint and returns the
matching records.
Handles authentication, query filters, nextLink pagination,
and automatic retries for throttled requests.

## EXAMPLES

### EXAMPLE 1
```
Get-PpeOdata -EnvironmentId "ContosoEnv" -Entity "accounts"
```

Retrieves every record from one OData entity.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Entity to select the "accounts" entity set.

### EXAMPLE 2
```
Get-PpeOdata -EnvironmentId "ContosoEnv" -Entity "systemusers" -ODataQuery "`$filter=isdisabled eq false&`$select=fullname,systemuserid"
```

Retrieves only enabled system users with two selected fields.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Entity to select the "systemusers" entity set.
It uses -ODataQuery to send the filter and select expressions.

### EXAMPLE 3
```
Get-PpeOdata -EnvironmentId "ContosoEnv" -Entity "accounts" -TraverseNextLink
```

Follows pagination links until every page is returned.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Entity to select the "accounts" entity set.
It uses -TraverseNextLink to request all pages.

### EXAMPLE 4
```
Get-PpeOdata -EnvironmentId "ContosoEnv" -Entity "accounts" -TraverseNextLink -ThrottleSeed 3
```

Pauses between pages to reduce the risk of throttling.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Entity to select the "accounts" entity set.
It uses -TraverseNextLink to request all pages.
It uses -ThrottleSeed 3 to wait up to three seconds between pages.

### EXAMPLE 5
```
Get-PpeOdata -EnvironmentId "ContosoEnv" -Entity "accounts" -AsExcelOutput
```

Exports every retrieved record to an Excel file.
It uses -EnvironmentId to select the "ContosoEnv" environment.
It uses -Entity to select the "accounts" entity set.
It uses -AsExcelOutput to write the records to a workbook.

## PARAMETERS

### -EnvironmentId
Environment name or environment GUID (PPAC).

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
"accounts" or "systemusers".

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
'$filter=statecode eq 0'.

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
