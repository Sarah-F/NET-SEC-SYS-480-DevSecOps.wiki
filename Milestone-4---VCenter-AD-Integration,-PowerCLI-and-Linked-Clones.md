# Milestone 4 - VCenter AD Integration, PowerCLI and Linked Clones

## Get LDAPS running on dc1
* how to create an enterprise certificate authority 
* https://learn.microsoft.com/en-us/powershell/module/adcsdeployment/install-adcscertificationauthority?view=windowsserver2022-ps
* https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-credential?view=powershell-7.3
* In xubuntu-wan, go to the vsphere, select dc1, and click open console
![image](https://user-images.githubusercontent.com/60114072/217569306-2e7024b1-e293-4ea0-8bd9-42bdd6ade327.png)
* In dc1 open powershell, run as admin
```
Install-WindowsFeature Adcs-Cert-Authority -IncludeManagemenTools
$c = Get-Credential
Install-AdcsCertificationAuthority -CAType EnterpriseRootCa -CACommonName dc1Cert2 -Credential $c -CryptoProviderName "ECDSA_P256#Microsoft Software Key Storage Provider" -KeyLength 256 -HashAlgorithmName SHA256 -ValidityPeriod Years -ValidityPeriodUnits 3
y
```
![image](https://user-images.githubusercontent.com/60114072/217563493-82b16ad0-b7bb-4e78-a587-c1c305c4e562.png)
![image](https://user-images.githubusercontent.com/60114072/217564216-ff0e9a3d-0efe-4028-8866-d24490d8fe5e.png)

* restart dc1, reopen powershell, run as administrator
```
netstat -ano | findstr 636
```
![image](https://user-images.githubusercontent.com/60114072/217565951-f4eb94f1-24c4-4c5d-a63f-1338de1f9426.png)

* If you go to server manager, click on AD CS, right click on dc1 and select certificate authority, you can see the certificate you just made
![image](https://user-images.githubusercontent.com/60114072/217566794-3b1a5916-9f6a-4ccb-b575-22969a2b3ff0.png)

## Joining the Active Directory Domain Vcenter / Integrate Active Directory on Vcenter
* On xubuntu-wan, in vsphere, go back to the main page, click  on the menu button in the top-left-hand corner, click administration
![image](https://user-images.githubusercontent.com/60114072/217569904-262da37e-34bd-43c2-b7a3-2f9d5d6d1e87.png)

* In Administration, scroll down to Single Sign On, select configuration, and click Active Directory Domain
![image](https://user-images.githubusercontent.com/60114072/217570431-82be9b2f-25f8-489a-92d6-7ac4a2e76b7b.png)
* Then click Join AD, enter the information in the image below, click join
![image](https://user-images.githubusercontent.com/60114072/217571033-c8426f1b-3428-4a10-a5f4-79abc73703a3.png)

