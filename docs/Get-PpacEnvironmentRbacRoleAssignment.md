---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment
schema: 2.0.0
---

# Get-PpacEnvironmentRbacRoleAssignment

## SYNOPSIS
Search environment RBAC role assignments through the Power Platform API.

## SYNTAX

```
Get-PpacEnvironmentRbacRoleAssignment [-EnvironmentId] <String> [-Scope] <String>
 [[-ServicePrincipalId] <String>] [[-PrincipalType] <String>] [[-Permission] <String>] [-IncludeParentScopes]
 [-IncludeNestedScopes] [-ExpandEnvironmentGroups] [-ExpandEnvironmentClusters] [-ExpandSecurityGroups]
 [-IncludeVirtualEntraRoleAssignments] [[-ContinuationToken] <String>] [-AsExcelOutput]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Searches environment role assignments through the Power Platform API.

Only supplied filters are sent and matching assignments are returned.

## EXAMPLES

### EXAMPLE 1
```
Get-PpacEnvironmentRbacRoleAssignment -EnvironmentId "00000000-0000-0000-0000-000000000000" -Scope "/tenants/00000000-0000-0000-0000-000000000000"
```

Searches assignments within the environment.
It uses -EnvironmentId to select the environment.
It uses -Scope to select the search scope.

### EXAMPLE 2
```
Get-PpacEnvironmentRbacRoleAssignment -EnvironmentId "00000000-0000-0000-0000-000000000000" -Scope "/tenants/00000000-0000-0000-0000-000000000000" -ServicePrincipalId "11111111-1111-1111-1111-111111111111" -PrincipalType "ApplicationUser" -Permission "Read"
```

Searches assignments for a principal with a permission filter.
It uses -EnvironmentId to select the environment.
It uses -Scope to select the search scope.
It uses -ServicePrincipalId to select the principal.
It uses -PrincipalType to select the principal type.
It uses -Permission to select the permission filter.

### EXAMPLE 3
```
Get-PpacEnvironmentRbacRoleAssignment -EnvironmentId "00000000-0000-0000-0000-000000000000" -Scope "/tenants/00000000-0000-0000-0000-000000000000" -IncludeParentScopes -IncludeNestedScopes -AsExcelOutput
```

Exports assignments including parent and nested scopes.
It uses -EnvironmentId to select the environment.
It uses -Scope to select the search scope.
It uses -IncludeParentScopes to include parent scopes.
It uses -IncludeNestedScopes to include nested scopes.
It uses -AsExcelOutput to write an Excel file.

### EXAMPLE 4
```
Get-PpacEnvironmentRbacRoleAssignment -EnvironmentId "00000000-0000-0000-0000-000000000000" -Scope "/tenants/00000000-0000-0000-0000-000000000000" -ExpandEnvironmentGroups -ExpandEnvironmentClusters -ExpandSecurityGroups -IncludeVirtualEntraRoleAssignments -ContinuationToken "abc"
```

Searches assignments with expanded memberships and paging.
It uses -EnvironmentId to select the environment.
It uses -Scope to select the search scope.
It uses -ExpandEnvironmentGroups to expand group memberships.
It uses -ExpandEnvironmentClusters to expand cluster memberships.
It uses -ExpandSecurityGroups to expand security memberships.
It uses -IncludeVirtualEntraRoleAssignments to include virtual assignments.
It uses -ContinuationToken to continue a paged search.

## PARAMETERS

### -EnvironmentId
The unique identifier of the environment to search within.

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

### -Scope
The scope to search, such as a tenant or environment scope path.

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

### -ServicePrincipalId
The object id of the principal to filter the search by.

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

### -PrincipalType
The principal type to filter by, such as user or application.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Permission
The permission name to filter the search results by.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -IncludeParentScopes
Includes assignments from parent scopes in the search results.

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

### -IncludeNestedScopes
Includes assignments from nested scopes in the search results.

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

### -ExpandEnvironmentGroups
Expands environment group memberships in the search results.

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

### -ExpandEnvironmentClusters
Expands environment cluster memberships in the search results.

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

### -ExpandSecurityGroups
Expands security group memberships in the search results.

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

### -IncludeVirtualEntraRoleAssignments
Includes virtual Entra role assignments in the search results.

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

### -ContinuationToken
The continuation token for the next page of search results.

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

### D365Bap.Tools.PpacRbacRoleAssignment[]
### System.Object[]
## NOTES
Author: d365bap.tools contributors

## RELATED LINKS

[https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment](https://learn.microsoft.com/en-us/power-platform/admin/programmability-tutorial-rbac-role-assignment)

[https://learn.microsoft.com/en-us/power-platform/admin/programmability-authentication-v2](https://learn.microsoft.com/en-us/power-platform/admin/programmability-authentication-v2)
