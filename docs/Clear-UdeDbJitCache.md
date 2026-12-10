---
external help file: d365bap.tools-help.xml
Module Name: d365bap.tools
online version:
schema: 2.0.0
---

# Clear-UdeDbJitCache

## SYNOPSIS
Clears the JIT cache for the UDE database.

## SYNTAX

```
Clear-UdeDbJitCache [-Force] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Removes expired JIT cache entries and their stored SSMS credentials.
It can also reset the cache and remove the stored credentials for Spartan jit users.

## EXAMPLES

### EXAMPLE 1
```
Clear-UdeDbJitCache
```

It removes stored SSMS credentials for expired JIT entries.

### EXAMPLE 2
```
Clear-UdeDbJitCache -Force
```

It uses -Force to reset the JIT cache.
It removes stored SSMS credentials for Spartan jit users.

## PARAMETERS

### -Force
Resets the JIT cache and removes stored SSMS credentials for Spartan jit users.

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

### System.Void
## NOTES
Author: Mötz Jensen (@Splaxi)

## RELATED LINKS

[about_d365bap.tools.Ude]()
