---
external help file: SophosCentral-help.xml
Module Name: SophosCentral
online version: https://developer.sophos.com/docs/xdr-query-v1/1/routes/queries/runs/get
schema: 2.0.0
---

# Get-SophosCentralXDRQueryRun

## SYNOPSIS
Get the list of query runs, or return the results of one run

## SYNTAX

### nullParam (Default)
```
Get-SophosCentralXDRQueryRun [<CommonParameters>]
```

### Results
```
Get-SophosCentralXDRQueryRun -RunID <String> [-Results] [<CommonParameters>]
```

### Run ID
```
Get-SophosCentralXDRQueryRun -RunID <String> [<CommonParameters>]
```

## DESCRIPTION
Get the list of query runs, or return the results of one run

## EXAMPLES

### EXAMPLE 1
```
Get-SophosCentralXDRQueryRun
```

### EXAMPLE 2
```
Get-SophosCentralXDRQueryRun -RunID 'a9a5c6a3-5467-4bf3-87b0-ebdd4022056a'
```

### EXAMPLE 3
```
Get-SophosCentralXDRQueryRun -RunID 'a9a5c6a3-5467-4bf3-87b0-ebdd4022056a' -Results
```

## PARAMETERS

### -RunID
{{ Fill RunID Description }}

```yaml
Type: String
Parameter Sets: Results, Run ID
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Results
{{ Fill Results Description }}

```yaml
Type: SwitchParameter
Parameter Sets: Results
Aliases:

Required: True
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

## RELATED LINKS

[https://developer.sophos.com/docs/xdr-query-v1/1/routes/queries/runs/get](https://developer.sophos.com/docs/xdr-query-v1/1/routes/queries/runs/get)

[https://developer.sophos.com/docs/xdr-query-v1/1/routes/queries/runs/%7BrunId%7D/get](https://developer.sophos.com/docs/xdr-query-v1/1/routes/queries/runs/%7BrunId%7D/get)

[https://developer.sophos.com/docs/xdr-query-v1/1/routes/queries/runs/%7BrunId%7D/results/get](https://developer.sophos.com/docs/xdr-query-v1/1/routes/queries/runs/%7BrunId%7D/results/get)

