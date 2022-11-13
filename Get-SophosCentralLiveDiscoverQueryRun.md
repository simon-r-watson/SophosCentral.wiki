---
external help file: SophosCentral-help.xml
Module Name: SophosCentral
online version: https://developer.sophos.com/docs/live-discover-v1/1/routes/queries/runs/get
schema: 2.0.0
---

# Get-SophosCentralLiveDiscoverQueryRun

## SYNOPSIS
Get the list of query runs, or return the results of one run

## SYNTAX

### nullParam (Default)
```
Get-SophosCentralLiveDiscoverQueryRun [<CommonParameters>]
```

### Default
```
Get-SophosCentralLiveDiscoverQueryRun [-Sort <Array>] [-Fields <Array>] [-QueryId <String>]
 [-CategoryId <String>] [-Status <Array>] [-Result <Array>] [-createdByPrincipalType <Array>]
 [<CommonParameters>]
```

### Endpoints
```
Get-SophosCentralLiveDiscoverQueryRun [-Sort <Array>] -RunID <String> [-Endpoints] [<CommonParameters>]
```

### Results
```
Get-SophosCentralLiveDiscoverQueryRun [-Sort <Array>] -RunID <String> [-Results] [<CommonParameters>]
```

### RunID
```
Get-SophosCentralLiveDiscoverQueryRun [-Fields <Array>] -RunID <String> [<CommonParameters>]
```

## DESCRIPTION
Get the list of query runs, or return the results of one run

## EXAMPLES

### EXAMPLE 1
```
Get-SophosCentralLiveDiscoverQueryRun
```

### EXAMPLE 2
```
Get-SophosCentralLiveDiscoverQueryRun -RunID 'a9a5c6a3-5467-4bf3-87b0-ebdd4022056a'
```

### EXAMPLE 3
```
Get-SophosCentralLiveDiscoverQueryRun-RunID 'a9a5c6a3-5467-4bf3-87b0-ebdd4022056a' -Results
```

## PARAMETERS

### -Sort
{{ Fill Sort Description }}

```yaml
Type: Array
Parameter Sets: Default, Endpoints, Results
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Fields
{{ Fill Fields Description }}

```yaml
Type: Array
Parameter Sets: Default, RunID
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -QueryId
{{ Fill QueryId Description }}

```yaml
Type: String
Parameter Sets: Default
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -CategoryId
{{ Fill CategoryId Description }}

```yaml
Type: String
Parameter Sets: Default
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Status
{{ Fill Status Description }}

```yaml
Type: Array
Parameter Sets: Default
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Result
{{ Fill Result Description }}

```yaml
Type: Array
Parameter Sets: Default
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -createdByPrincipalType
{{ Fill createdByPrincipalType Description }}

```yaml
Type: Array
Parameter Sets: Default
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -RunID
{{ Fill RunID Description }}

```yaml
Type: String
Parameter Sets: Endpoints, Results, RunID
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

### -Endpoints
{{ Fill Endpoints Description }}

```yaml
Type: SwitchParameter
Parameter Sets: Endpoints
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

[https://developer.sophos.com/docs/live-discover-v1/1/routes/queries/runs/get](https://developer.sophos.com/docs/live-discover-v1/1/routes/queries/runs/get)

[https://developer.sophos.com/docs/live-discover-v1/1/routes/queries/runs/%7BrunId%7D/get](https://developer.sophos.com/docs/live-discover-v1/1/routes/queries/runs/%7BrunId%7D/get)

[https://developer.sophos.com/docs/live-discover-v1/1/routes/queries/runs/%7BrunId%7D/results/get](https://developer.sophos.com/docs/live-discover-v1/1/routes/queries/runs/%7BrunId%7D/results/get)

