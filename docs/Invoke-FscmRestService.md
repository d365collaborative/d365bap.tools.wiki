---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version: https://github.com/d365collaborative/d365bap.tools/wiki/AOS-Capacity-Math
schema: 2.0.0
---

# Invoke-FscmRestService

## SYNOPSIS
Invokes a REST service operation in Finance and Supply Chain Management (FSCM).

## SYNTAX

```
Invoke-FscmRestService [-EnvironmentId] <String> [-Endpoint] <String> [[-Method] <String>]
 [[-Payload] <String>] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Sends an authenticated request to a custom service operation in
Finance and Operations and returns the response object.

## EXAMPLES

### EXAMPLE 1
```
Invoke-FscmRestService -EnvironmentId "eec2c631-a74f-4f7c-b5a4-67d0ee4c0b3c" -Endpoint "MyServiceGroup/MyService/GetData"
```

Calls the operation with the default POST method and no payload.
It uses -EnvironmentId to select the target environment.
It uses -Endpoint to address the service operation.
It uses the default -Method Post to send a POST request.

### EXAMPLE 2
```
Invoke-FscmRestService -EnvironmentId "eec2c631-a74f-4f7c-b5a4-67d0ee4c0b3c" -Endpoint "MyServiceGroup/MyService/GetData" -Method Get
```

Calls the operation with a GET request.
It uses -EnvironmentId to select the target environment.
It uses -Endpoint to address the service operation.
It uses -Method Get to send a GET request.

### EXAMPLE 3
```
$payload = '{"_contract": {"CustomerAccount": "US-001"}}'
PS C:\> Invoke-FscmRestService -EnvironmentId "eec2c631-a74f-4f7c-b5a4-67d0ee4c0b3c" -Endpoint "MyServiceGroup/MyService/GetCustomer" -Payload $payload
```

Sends a structured JSON payload with the default POST method.
It uses -EnvironmentId to select the target environment.
It uses -Endpoint to address the service operation.
It uses -Payload $payload to send the request body.
It uses the default -Method Post to send a POST request.

## PARAMETERS

### -EnvironmentId
Environment name, environment GUID (PPAC), or LCS environment ID.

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

### -Endpoint
Service operation path in the form ServiceGroup/Service/Operation.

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

### -Method
HTTP method used for the call: Get or Post.

Default: Post

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: Post
Accept pipeline input: False
Accept wildcard characters: False
```

### -Payload
Raw JSON request body sent with a POST call.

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Management.Automation.PSObject
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS
