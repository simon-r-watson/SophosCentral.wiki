---
external help file: SophosCentral-help.xml
Module Name: SophosCentral
online version: https://developer.sophos.com/getting-started-tenant
schema: 2.0.0
---

# Connect-SophosCentral

## SYNOPSIS
Connect to Sophos Central using your client ID and client secret, from you API credentials/service principal

## SYNTAX

### StdAuth
```
Connect-SophosCentral -ClientID <String> [-ClientSecret <SecureString>] [-AccessTokenOnly] [<CommonParameters>]
```

### SecretVaultAuth
```
Connect-SophosCentral [-SecretVault] [-AzKeyVault] [-SecretVaultName <String>]
 [-SecretVaultClientIDName <String>] [-SecretVaultClientSecretName <String>] [<CommonParameters>]
```

## DESCRIPTION
Connect to Sophos Central using your client ID and client secret, from you API credentials/service principal

Sophos customers can connect to their tenant using a client id/secret.
Follow Step 1 here to create it
https://developer.sophos.com/getting-started-tenant

Sophos partners can use a partner client id/secret to connect to their customer tenants.
Follow Step 1 here to create it
https://developer.sophos.com/getting-started

## EXAMPLES

### EXAMPLE 1
```
Connect-SophosCentral -ClientID "asdkjsdfksjdf" -ClientSecret (Read-Host -AsSecureString -Prompt "Client Secret:")
```

### EXAMPLE 2
```
Connect-SophosCentral -SecretVaultAuth -AzKeyVault
```

Connect using default values for Secret Key Vault name, Client ID name, and Client Secret name, with secret vault configured to use Azure Key Vault

### EXAMPLE 3
```
Connect-SophosCentral -SecretVaultAuth -AzKeyVault -SecretVaultName 'secrets' -SecretVaultClientIDName 'sophosclientid' -SecretVaultClientSecretName 'sophosclientsecret'
```

Connect using custom Secret Vault name, Client ID Name, and Client Secret Name, with secret vault configured to use Azure Key Vault

### EXAMPLE 4
```
Connect-SophosCentral -SecretVaultAuth -SecretVaultName 'secrets' -SecretVaultClientIDName 'sophosclientid' -SecretVaultClientSecretName 'sophosclientsecret'
```

Connect using custom Secret Vault name, Client ID Name, and Client Secret Name when using a locally stored Secret Vault (or another Microsoft.PowerShell.SecretManagement integration)

## PARAMETERS

### -ClientID
The client ID from the Sophos Central API credential/service principal

```yaml
Type: String
Parameter Sets: StdAuth
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ClientSecret
The client secret from the Sophos Central API credential/service principal

```yaml
Type: SecureString
Parameter Sets: StdAuth
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -AccessTokenOnly
Internal use (for this module) only.
Used to generate a new access token when the current one expires

```yaml
Type: SwitchParameter
Parameter Sets: StdAuth
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -SecretVault
Login using a client ID and client secret retrieved from Secret Vault (Microsoft.PowerShell.SecretManagement).
Setup example found in https://github.com/simon-r-watson/SophosCentral/wiki/AzureKeyVaultExample

```yaml
Type: SwitchParameter
Parameter Sets: SecretVaultAuth
Aliases:

Required: True
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -AzKeyVault
Use when the Secret Vault is stored in Azure Key Vault
Uses the Microsoft.PowerShell.SecretManagement and Az.KeyVault modules for retrieving secrets
Setup example found in https://github.com/simon-r-watson/SophosCentral/wiki/AzureKeyVaultExample

```yaml
Type: SwitchParameter
Parameter Sets: SecretVaultAuth
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -SecretVaultName
{{ Fill SecretVaultName Description }}

```yaml
Type: String
Parameter Sets: SecretVaultAuth
Aliases:

Required: False
Position: Named
Default value: AzKV
Accept pipeline input: False
Accept wildcard characters: False
```

### -SecretVaultClientIDName
{{ Fill SecretVaultClientIDName Description }}

```yaml
Type: String
Parameter Sets: SecretVaultAuth
Aliases:

Required: False
Position: Named
Default value: SophosCentral-Partner-ClientID
Accept pipeline input: False
Accept wildcard characters: False
```

### -SecretVaultClientSecretName
{{ Fill SecretVaultClientSecretName Description }}

```yaml
Type: String
Parameter Sets: SecretVaultAuth
Aliases:

Required: False
Position: Named
Default value: SophosCentral-Partner-ClientSecret
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS

[https://developer.sophos.com/getting-started-tenant](https://developer.sophos.com/getting-started-tenant)

[https://developer.sophos.com/getting-started](https://developer.sophos.com/getting-started)

