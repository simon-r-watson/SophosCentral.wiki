---
external help file: SophosCentral-help.xml
Module Name: SophosCentral
online version: https://developer.sophos.com/getting-started
schema: 2.0.0
---

# Connect-SophosCentralCustomerTenant

## SYNOPSIS
Connect to a Customer tenant (for Sophos partners/enterprise customers only)

## SYNTAX

### ByID
```
Connect-SophosCentralCustomerTenant -CustomerTenantID <String> [-SkipConnectionTest] [-PerformConnectionTest]
 [-ForceTenantRefresh] [<CommonParameters>]
```

### BySearchString
```
Connect-SophosCentralCustomerTenant -CustomerNameSearch <String> [-SkipConnectionTest] [-PerformConnectionTest]
 [-ForceTenantRefresh] [<CommonParameters>]
```

## DESCRIPTION
Connect to a Customer tenant (for Sophos partners/enterprise customers only).
You must connect with "Connect-SophosCentral" first using a partners/enterprise service principal

To find the customer tenant ID, use the "Get-SophosCentralCustomerTenant" function.

Enterprise customers must have the following set within the sub estates/tenants your connecting to - https://support.sophos.com/support/s/article/KB-000036994?language=en_US
Partners should follow similar instructions in the customer tenants - this is enabled by default for trials/new accounts created from the Partner Dashboard

## EXAMPLES

### EXAMPLE 1
```
Connect-SophosCentralCustomerTenant -CustomerTenantID "7d565595-e281-4128-9711-c97eb1d202c5"
```

Connect to the tenant with an ID of "7d565595-e281-4128-9711-c97eb1d202c5"

### EXAMPLE 2
```
Connect-SophosCentralCustomerTenant -CustomerNameSearch "Contoso*"
```

Connect to Contoso

### EXAMPLE 3
```
Connect-SophosCentralCustomerTenant -CustomerNameSearch "Contoso*" -PerformConnectionTest
```

Connect to Contoso and perform connection test

### EXAMPLE 4
```
Connect-SophosCentralCustomerTenant -CustomerNameSearch "Contoso*"
```

Connect to Contoso whilst refreshing the cache of tenants stored in memory

## PARAMETERS

### -CustomerTenantID
The Customers tenant ID

```yaml
Type: String
Parameter Sets: ByID
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -CustomerNameSearch
Search the tenants you have access to by their name in Sophos Central, use "*" as a wildcard.
For example, if you want to connect to "Contoso Legal" \`
you could enter "Contoso*" here.

```yaml
Type: String
Parameter Sets: BySearchString
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -SkipConnectionTest
{{ Fill SkipConnectionTest Description }}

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

### -PerformConnectionTest
Setting this will perform a connection test to the tenant.
The connection test currently works by doing a test call to the alerts API, as all Sophos Central tenants should have this feature enabled.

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

### -ForceTenantRefresh
{{ Fill ForceTenantRefresh Description }}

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

## NOTES

## RELATED LINKS

[https://developer.sophos.com/getting-started](https://developer.sophos.com/getting-started)

