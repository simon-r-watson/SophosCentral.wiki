---
external help file: SophosCentral-help.xml
Module Name: SophosCentral
online version: https://developer.sophos.com/docs/endpoint-v1/1/routes/endpoints/%7BendpointId%7D/get
schema: 2.0.0
---

# Get-SophosCentralEndpoint

## SYNOPSIS
Get Endpoints in Sophos Central (Workstations, Servers)

## SYNTAX

```
Get-SophosCentralEndpoint [[-HealthStatus] <String>] [[-Type] <String>] [[-TamperProtectionEnabled] <Boolean>]
 [[-LockdownStatus] <String>] [[-IsolationStatus] <String>] [[-HostnameContains] <String>]
 [[-IpAddresses] <String>] [[-MacAddresses] <String>] [<CommonParameters>]
```

## DESCRIPTION
Get Endpoints in Sophos Central (Workstations, Servers)

## EXAMPLES

### EXAMPLE 1
```
Get-SophosCentralEndpoint
List all endpoints in the tenant
```

### EXAMPLE 2
```
Get-SophosCentralEndpoint -HealthStatus 'bad'
List all endpoints with a bad health status
```

### EXAMPLE 3
```
Get-SophosCentralEndpoint -TamperProtectionEnabled $false
List all endpoints with tamper protection disabled
```

## PARAMETERS

### -HealthStatus
{{ Fill HealthStatus Description }}

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Type
{{ Fill Type Description }}

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -TamperProtectionEnabled
{{ Fill TamperProtectionEnabled Description }}

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -LockdownStatus
{{ Fill LockdownStatus Description }}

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

### -IsolationStatus
{{ Fill IsolationStatus Description }}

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

### -HostnameContains
{{ Fill HostnameContains Description }}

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

### -IpAddresses
{{ Fill IpAddresses Description }}

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -MacAddresses
{{ Fill MacAddresses Description }}

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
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

[https://developer.sophos.com/docs/endpoint-v1/1/routes/endpoints/%7BendpointId%7D/get](https://developer.sophos.com/docs/endpoint-v1/1/routes/endpoints/%7BendpointId%7D/get)

