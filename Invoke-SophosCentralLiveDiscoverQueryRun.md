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

### CustomBody
```
Invoke-SophosCentralLiveDiscoverQueryRun -customBody <Hashtable> [<CommonParameters>]
```

### CannedQuery
```
Invoke-SophosCentralLiveDiscoverQueryRun [-categoryId <String>] -queryId <String> [-healthStatus <Array>]
 [-type <Array>] [-tamperProtectionEnabled <Boolean>] [-lockdownStatus <Array>] [-ids <Array>]
 [-lastSeenBefore <String>] [-lastSeenAfter <String>] [-hostnameContains <String>]
 [-associatedPersonContains <String>] [-groupNameContains <String>] [-os <Array>] [-ipAddresses <Array>]
 [-search <String>] [-searchFields <Array>] [-variables <Array>] [<CommonParameters>]
```

### CustomQuery
```
Invoke-SophosCentralLiveDiscoverQueryRun -query <String> [-queryName <String>] [-healthStatus <Array>]
 [-type <Array>] [-tamperProtectionEnabled <Boolean>] [-lockdownStatus <Array>] [-ids <Array>]
 [-lastSeenBefore <String>] [-lastSeenAfter <String>] [-hostnameContains <String>]
 [-associatedPersonContains <String>] [-groupNameContains <String>] [-os <Array>] [-ipAddresses <Array>]
 [-search <String>] [-searchFields <Array>] [-variables <Array>] [<CommonParameters>]
```

## DESCRIPTION
Run a saved EDR query or an ad hoc query on remote endpoints.

## EXAMPLES

### EXAMPLE 1
```
Full custom body:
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

### EXAMPLE 2
```
Custom query with filters:
Invoke-SophosCentralLiveDiscoverQueryRun -query "select * from file WHERE path = 'c:\windows\system32\drivers\etc\hosts'" -endpointFilters (@{hostnameContains="17"},@{type=@("computer")})
```

### EXAMPLE 3
```
Invoke-SophosCentralLiveDiscoverQueryRun -query "select * from file WHERE path = 'c:\windows\system32\drivers\etc\hosts'" -ipAddresses ("192.168.0.1") -hostnameContains "cthulu"
```

### EXAMPLE 4
```
Custom query with variables:
Invoke-SophosCentralLiveDiscoverQueryRun -query 'select * from file WHERE path = $$path$$' -ipAddresses ("192.168.0.1") -variables (@{name='path';dataType='text';value='c:\windows\system32\drivers\etc\host'})
```

### EXAMPLE 5
```
Canned query with variables and filter:
Variables are an array of hashes!:
Invoke-SophosCentralLiveDiscoverQueryRun -queryID c2942032-fecc-4b04-b3e8-f0485bc3f40a -variables @(
    @{name='start_time';dataType='dateTime';value=(get-date).addDays(-5)},
    @{name='ip_address';dataType='text';value='8.8.8.8'},
    @{name='end_time';dataType='dateTime';value=get-date}) -ipAddresses ("192.168.0.1")
```

## PARAMETERS

### -customBody
The query to run as a hashtable, see this for query options - https://developer.sophos.com/docs/live-discover-query-v1/1/routes/queries/runs/post
The values in the example bodies below may not be correct (such as the variables sub hash tables), but the structure of the hashtable should be correct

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

### -categoryId
string (uuid)
Query category ID.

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
string (uuid)
Saved query ID.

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

### -query
string
SQL statement for the query.
This can contain replacement variables wrapped in $$ (double dollar sign) delimiters.
15 ≤ length ≤ 50000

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
string
Name for the ad hoc query.
1 ≤ length ≤ 300.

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

### -healthStatus
array
Find endpoints by health status.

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
array
Find endpoints by type.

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
boolean
Find endpoints by whether Tamper Protection is turned on.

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
array
Find endpoints by lockdown status.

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
array
Find endpoints with the specified IDs.
Must contain from 1 to 1000 items.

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
string
Find endpoints that were last seen before the given date and time (UTC) or a duration relative to the current date and time (exclusive).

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
string
Find endpoints that were last seen after the given date and time (UTC) or a duration relative to the current date and time (inclusive).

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
string
Find endpoints where the hostname contains the given string.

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
string
Find endpoints where the name of the person associated with the endpoint contains the given string.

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
string
Find endpoints where the name of the group the endpoint is in contains the given string.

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
array
Matches endpoints with any of the supplied operating system versions.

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

### -ipAddresses
array
Find endpoints by IP addresses.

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
string
Term to search for in the specified search fields.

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
array
List of search fields for finding the given search term.
Defaults to all applicable fields.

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
Values of variables to be replaced in the template SQL.
Array of hashes each contains the following keys:
    name        Variable name
    dataType    Data types supported for EDR Data Lake queries.
                The following values are allowed:
                    double, integer, text, dateTime, boolean
    value	    String value of the variable.
    pivotType	The meaning of an input parameter of a query.
                The following values are allowed:
                    deviceId, deviceName, sophosPid, ipAddress, username, sha256, filePath, registryKey, url

Filter parameters - up to 5 may be specified - if no filter parameter are specified the matchEndpoints=all is added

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

