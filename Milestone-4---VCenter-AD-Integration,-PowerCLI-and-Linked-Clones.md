# Milestone 4 - VCenter AD Integration, PowerCLI and Linked Clones

## Get LDAPS running on dc1
* how to create an enterprise certificate authority 
* https://learn.microsoft.com/en-us/powershell/module/adcsdeployment/install-adcscertificationauthority?view=windowsserver2022-ps
* In dc1 open powershell, run as admin
```
Install-WindowsFeature Adcs-Cert-Authority -IncludeManagemenTools
Install-AdcsCertificationAuthority -CAType EnterpriseRootCa -CACommonName -CryptoProviderName "ECDSA_P256#Microsoft Software Key Storage Provider" -KeyLength 256 -HashAlgorithmName SHA256 -ValidityPeriod Years -ValidityPeriodUnits 3
netstat -ano | findstr 636
```