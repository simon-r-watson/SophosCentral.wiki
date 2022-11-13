---
external help file: SophosCentral-help.xml
Module Name: SophosCentral
online version: https://developer.sophos.com/docs/Live-Discover-query-v1/1/routes/queries/runs/post
schema: 2.0.0
---

# Invoke-SophosCentralLiveDiscoverQueryRun

## SYNOPSIS
Run a saved EDR query or an ad hoc query on remote endpoints.

## SYNTAX

### CannedQuery
```
Invoke-SophosCentralLiveDiscoverQueryRun [-categoryId <String>] -queryId <String> [-endpointFilters <Array>]
 [-healthStatus <Array>] [-type <Array>] [-tamperProtectionEnabled <Boolean>] [-lockdownStatus <Array>]
 [-ids <Array>] [-lastSeenBefore <String>] [-lastSeenAfter <String>] [-hostnameContains <String>]
 [-associatedPersonContains <String>] [-groupNameContains <String>] [-os <String>] [-ipAddresses <Array>]
 [-search <String>] [-searchFields <Array>] [-variables <Array>] [<CommonParameters>]
```

### CustomBody
```
Invoke-SophosCentralLiveDiscoverQueryRun -customBody <Hashtable> [<CommonParameters>]
```

### CustomQuery
```
Invoke-SophosCentralLiveDiscoverQueryRun -Query <String> [-queryName <String>] [-endpointFilters <Array>]
 [-healthStatus <Array>] [-type <Array>] [-tamperProtectionEnabled <Boolean>] [-lockdownStatus <Array>]
 [-ids <Array>] [-lastSeenBefore <String>] [-lastSeenAfter <String>] [-hostnameContains <String>]
 [-associatedPersonContains <String>] [-groupNameContains <String>] [-os <String>] [-ipAddresses <Array>]
 [-search <String>] [-searchFields <Array>] [-variables <Array>] [<CommonParameters>]
```

## DESCRIPTION
Run a saved EDR query or an ad hoc query on remote endpoints.

The values in the example bodies below may not be correct (such as the variables sub hashtables), but the structure of the hashtable should be correct

## EXAMPLES

### EXAMPLE 1
```
$body = @{
    'matchEndpoints' = @{
        'filters' = @(
            @{
                'hostnameContains' = '17'
            }
        )
    }
    'adHocQuery' = @{
        'template' = 'select * from file WHERE path = ''c:\windows\system32\drivers\etc\hosts'''
        'name' = 'HostFile'
    }
}
$query = Invoke-SophosCentralLiveDiscoverQueryRun -customBody $body
```

### EXAMPLE 2
```
Invoke-SophosCentralLiveDiscoverQueryRun -query "select * from file WHERE path = 'c:\windows\system32\drivers\etc\hosts'" -endpointFilters (@{hostnameContains="17"},@{type=@("computer")})
```

### EXAMPLE 3
```
Invoke-SophosCentralLiveDiscoverQueryRun -query "select * from file WHERE path = 'c:\windows\system32\drivers\etc\hosts'" -endpointFilters (@{hostnameContains="17"},@{type=@("computer")})
```

### EXAMPLE 4
```
Invoke-SophosCentralLiveDiscoverQueryRun -query "select * from file WHERE path = 'c:\windows\system32\drivers\etc\hosts'" -ipAddresses ("10.164.5.150") -hostnameContains "17"
```

### EXAMPLE 5
```
Invoke-SophosCentralLiveDiscoverQueryRun -query 'select * from file WHERE path = $$path$$' -ipAddresses ("10.164.5.150") -variables (@{name='path';dataType='text';value='c:\windows\system32\drivers\etc\host'}) -verbose
```

## PARAMETERS

### -categoryId
{{ Fill categoryId Description }}

```yaml
Type: String
Parameter Sets: CannedQuery
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -queryId
{{ Fill queryId Description }}

```yaml
Type: String
Parameter Sets: CannedQuery
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -customBody
The query to run as a hashtable, see this for query options - https://developer.sophos.com/docs/live-discover-query-v1/1/routes/queries/runs/post

```yaml
Type: Hashtable
Parameter Sets: CustomBody
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Query
{{ Fill Query Description }}

```yaml
Type: String
Parameter Sets: CustomQuery
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -queryName
{{ Fill queryName Description }}

```yaml
Type: String
Parameter Sets: CustomQuery
Aliases:

Required: False
Position: Named
Default value: AdHoc
Accept pipeline input: False
Accept wildcard characters: False
```

### -endpointFilters
{{ Fill endpointFilters Description }}

```yaml
Type: Array
Parameter Sets: CannedQuery, CustomQuery
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -healthStatus
{{ Fill healthStatus Description }}

```yaml
Type: Array
Parameter Sets: CannedQuery, CustomQuery
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -type
{{ Fill type Description }}

```yaml
Type: Array
Parameter Sets: CannedQuery, CustomQuery
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -tamperProtectionEnabled
{{ Fill tamperProtectionEnabled Description }}

```yaml
Type: Boolean
Parameter Sets: CannedQuery, CustomQuery
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -lockdownStatus
{{ Fill lockdownStatus Description }}

```yaml
Type: Array
Parameter Sets: CannedQuery, CustomQuery
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ids
{{ Fill ids Description }}

```yaml
Type: Array
Parameter Sets: CannedQuery, CustomQuery
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -lastSeenBefore
{{ Fill lastSeenBefore Description }}

```yaml
Type: String
Parameter Sets: CannedQuery, CustomQuery
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -lastSeenAfter
{{ Fill lastSeenAfter Description }}

```yaml
Type: String
Parameter Sets: CannedQuery, CustomQuery
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -hostnameContains
{{ Fill hostnameContains Description }}

```yaml
Type: String
Parameter Sets: CannedQuery, CustomQuery
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -associatedPersonContains
{{ Fill associatedPersonContains Description }}

```yaml
Type: String
Parameter Sets: CannedQuery, CustomQuery
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -groupNameContains
{{ Fill groupNameContains Description }}

```yaml
Type: String
Parameter Sets: CannedQuery, CustomQuery
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -os
{{ Fill os Description }}

```yaml
Type: String
Parameter Sets: CannedQuery, CustomQuery
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ipAddresses
{{ Fill ipAddresses Description }}

```yaml
Type: Array
Parameter Sets: CannedQuery, CustomQuery
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -search
{{ Fill search Description }}

```yaml
Type: String
Parameter Sets: CannedQuery, CustomQuery
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -searchFields
{{ Fill searchFields Description }}

```yaml
Type: Array
Parameter Sets: CannedQuery, CustomQuery
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -variables
{{ Fill variables Description }}

```yaml
Type: Array
Parameter Sets: CannedQuery, CustomQuery
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS

[https://developer.sophos.com/docs/Live-Discover-query-v1/1/routes/queries/runs/post](https://developer.sophos.com/docs/Live-Discover-query-v1/1/routes/queries/runs/post)

