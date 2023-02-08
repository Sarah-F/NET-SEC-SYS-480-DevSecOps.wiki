# Milestone 2 - AD

# Syspreping your box
## Download windows server core 2019 iso
* Open cmd prompt and ssh into ESXi serve, then cd into the isos folder
```
ssh root@192.168.7.31
cd vmfs/volumes/datastore1-super21/isos
```
* Open a new chrome page and go to 192.168.3.120:8000, copy to link to the windows server core 2019 iso
```
wget http://192.168.3.120:8000/SW_DVD9_Win_Server_STD_CORE_2019_1909.4_64Bit_English_DC_STD_MLF_X22-29333.ISO
```
![image](https://user-images.githubusercontent.com/60114072/216067629-a9c3f1d2-7c72-4185-9305-2dd8bb6aeb1f.png)

## Creating a Domain Controller
* Click on virtual machines on the navigator menu image
* Click Create / Register VM, make sure the configuration matches the images below
  * 1.Select creation type image

![image](https://user-images.githubusercontent.com/60114072/216068530-b219fa43-9c48-4cb4-9e23-10f2f7b9865c.png)

  * 2.Select a name and guest OS image

![image](https://user-images.githubusercontent.com/60114072/216068806-7e2c8f6d-cc43-4549-b06e-52701dc30cb8.png)

  * 3.Select storage image:

![image](https://user-images.githubusercontent.com/60114072/216068903-3c13268c-ec7b-4b67-b658-a822de1ac688.png)

  * 4.Customize settings
    * Hard disk: open drop down
      * Disk provisioning: Thin provisioned
    * Network Adapter 1: VM Network
    * CD/DVD Drive: Datastore ISO file
      * You will be brought back to the isos file, select datastore1-super21, click isos, look for the windows server core 2019 iso, then click select 

![image](https://user-images.githubusercontent.com/60114072/216069195-9dbf6628-0ecd-4bad-b60c-66c32c9dceca.png)
![image](https://user-images.githubusercontent.com/60114072/216070156-7449c3a9-664b-407a-9c07-4e1565018d0c.png)
![image](https://user-images.githubusercontent.com/60114072/216070255-95c9f7e8-1ec4-41d5-af04-c1104c86bfbd.png)

    * Click next, then finish

* Click on your new domain controller, and power it on, select open console in new tab

#### Windows Server Setup
* After booting up, click next (at the language page), then click install now
![image](https://user-images.githubusercontent.com/60114072/216072114-f8f8ee0f-a12a-486f-8b51-e88860ab50c1.png)
* Select Windows Server 2019 Standard (Desktop Experience), click next
![image](https://user-images.githubusercontent.com/60114072/216072582-03d186bb-1f28-44b0-b18f-6c8c44104958.png)
* Accept terms and conditions, click next
* Select Custom Install

![image](https://user-images.githubusercontent.com/60114072/216072983-ef44ae7e-f790-4e70-9810-68659f54b6c8.png)
* Select Drive 0, click next
![image](https://user-images.githubusercontent.com/60114072/216073129-64724c0e-b966-4502-a2de-e43796dcba72.png)
* Windows will now install, this will take a minute or so, then the vm will reboot and you will be led to a page to enter your new password for the administrator account, don't enter a new password, just press control + shift + f3, and you will be led to sysprep audit mode
![image](https://user-images.githubusercontent.com/60114072/216074936-da0541db-c03d-48b0-92ff-d041e8103b80.png)
* The next thing you should see is the page in the image below
![image](https://user-images.githubusercontent.com/60114072/216079810-816afa33-0fdd-4b13-8dff-6c001c0df601.png)
* Open up a powershell window in admin mode
```
sconfig
5
M
```
![image](https://user-images.githubusercontent.com/60114072/216081444-281139b0-9a4a-4db5-aa46-f4467ef98d98.png)

```
9
~ change time zone to Eastern Time (US & Canada), click ok, click ok again
```
![image](https://user-images.githubusercontent.com/60114072/216082221-391dac72-9e10-4e28-89ae-1cfd62626309.png)

```
6
~ A new cmd prompt page will open
A
A
```
![image](https://user-images.githubusercontent.com/60114072/216082918-3b17d178-782a-4327-b109-f373dd342998.png)
<img width="865" alt="Screen Shot 2023-02-01 at 10 51 01 AM" src="https://user-images.githubusercontent.com/60114072/216093780-f0702020-fb23-4e6a-832b-d466f4cee25a.png">

* Repeat opening powershell as admin, the sconfig, 6, and A's untill you have no more applicable updates, a message to restart the computer will appear to complete the updates, click yes

<img width="533" alt="Screen Shot 2023-02-01 at 11 18 25 AM" src="https://user-images.githubusercontent.com/60114072/216100334-49517ba0-ea2a-4528-ba65-f8903125ab23.png">

#### Installing VMware tools on domain controller
* Go back to the ESXi page, right click on dc1, select Guest OS, click install VMware Tools

<img width="955" alt="Screen Shot 2023-02-01 at 11 20 42 AM" src="https://user-images.githubusercontent.com/60114072/216100905-894c083e-aa91-46c1-8629-ebb02136880d.png">
* Go back to the dc1 console, click file explorer, select DVD Drive (D:) VMware tools, click on setup64 
<img width="785" alt="Screen Shot 2023-02-01 at 11 34 12 AM" src="https://user-images.githubusercontent.com/60114072/216104556-5158ea97-4929-4976-b36a-7de0467c8ec5.png">

* A VMWare tools wizard should appear, click next, select typical, select install, select finish, then you will be asked to reboot
<img width="413" alt="Screen Shot 2023-02-01 at 11 35 47 AM" src="https://user-images.githubusercontent.com/60114072/216104940-1ce93972-f4ad-4b33-85e5-cef06e69d827.png">

#### More Sysprep
* In dc1, open powershell, run as admin
```
wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/windows-prep.ps1 -Outfile windows-prep.ps1
notepad .\windows-prep.ps1
```
* Edit the file to match the image below
  * Remove the comment(#) from lines 7, 8, 9, and 10 (Don't delete the entire line, just the comment)
  * Add a comment(#) in front of lines 14 and 15
  * Save and exit notepad
<img width="1005" alt="Screen Shot 2023-02-03 at 11 30 25 AM" src="https://user-images.githubusercontent.com/60114072/216656057-09ba0440-852f-4493-8fc8-dfb8b09b618e.png">

* Go back to the powershell window
```
Unblock-file .\windows-prep.ps1
Set-ExecutionPolicy RemoteSigned
Y
.\windows-prep.ps1
```
<img width="1152" alt="Screen Shot 2023-02-03 at 11 41 29 AM" src="https://user-images.githubusercontent.com/60114072/216658404-72315470-1387-4951-b91b-6563906daef9.png">

* You will be prompted to enter a new password for your deployer user, do so
* Then a box will pop up saying "another copy of this application is running", click ok
* Now reboot the box, click on the windows symbol on the bottom left corner, click on the power symbol and click restart
* After rebooting, you will see the SysPrep mode box, close this and reopen the windows-prep.ps1 file (open powershell, ```notepad .\windows-prep.ps1```)
<img width="492" alt="Screen Shot 2023-02-03 at 11 46 18 AM" src="https://user-images.githubusercontent.com/60114072/216659467-b30a7f6e-11e3-44a6-99bb-4ec756b372a0.png">

* Copy the highlighted line (line 13), and paste it in powershell, your machine will then power off
<img width="1007" alt="Screen Shot 2023-02-03 at 11 50 57 AM" src="https://user-images.githubusercontent.com/60114072/216660523-fc121a65-23b7-4516-bbe9-0bd449e541d6.png">

* Next we will remove the CD-ROM, and take a snapshot
* Go back to the ESXi server page, right click on dc1, select edit settings
  * Change CD/DVD from Datastore ISO File to Host Device, click save
<img width="773" alt="Screen Shot 2023-02-03 at 11 58 35 AM" src="https://user-images.githubusercontent.com/60114072/216662168-4f2dd808-d7db-434e-ac04-a4c7df725aca.png">

* Right click on dc1 again, click snapshot, select take snapshot
<img width="661" alt="Screen Shot 2023-02-03 at 11 59 29 AM" src="https://user-images.githubusercontent.com/60114072/216662378-6b4c7f21-42ae-499e-8624-0544f07ecf94.png">

* Name your snapshot Base-dc1 and click take snapshot
<img width="507" alt="Screen Shot 2023-02-03 at 12 02 05 PM" src="https://user-images.githubusercontent.com/60114072/216662961-e435b2c9-ba49-4a7e-9ad1-6baa7b3669c9.png">

# Installing the domain controller

## Editing dc1 configs
* Change the segment to 480-WAN give it an ip of 10.0.17.4/24 and a hostname of dc1, you will want DNS and Gateway pointing to vyos:10.0.17.2 initially.
* Go back to the ESXi server page, right click on dc1, select edit settings. Change Network Adapter 1 from VM Network to 480-WAN-PortGroup, click save
<img width="799" alt="Screen Shot 2023-02-04 at 11 39 00 AM" src="https://user-images.githubusercontent.com/60114072/216779116-8b0d55bb-f88b-4054-a32a-5372529e52d7.png">

* Open the dc1 vm, you will be asked to change the administrator password, do so
https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/rename-computer?view=powershell-7.3
https://www.faqforge.com/powershell/how-to-change-your-ip-address-in-windows-using-powershell/
https://learn.microsoft.com/en-us/powershell/module/nettcpip/set-netipaddress?view=windowsserver2022-ps
https://sid-500.com/2021/05/19/configure-nework-configuration-ip-address-dns-default-gateway-with-powershell/

* Log into deployer user
* Open powershell, run as administrator
### To change hostname
```
Rename-Computer -NewName "dc1" -DomainCredential Domain01\deployer -Restart
```
* Reopen powershell, run as administrator, run hostname to check if it has changed
```
hostname
```
<img width="245" alt="Screen Shot 2023-02-04 at 12 19 45 PM" src="https://user-images.githubusercontent.com/60114072/216780778-1791a5c4-1eb2-49fd-84ff-0d37e1a7c995.png">

### To reset ip address
```
Get-NetIPConfiguration 
```
* Make note of the interface index
<img width="474" alt="Screen Shot 2023-02-04 at 12 22 48 PM" src="https://user-images.githubusercontent.com/60114072/216780917-7d4e5628-2a28-4993-b5f5-0f65738f8d02.png">

```
New-NetIPAddress -InterfaceIndex 13 -IPAddress 10.0.17.4 -PrefixLength 24 -DefaultGateway 10.0.17.2
Set-DnsClientServerAddress -InterfaceIndex 13 -ServerAddresses 10.0.17.2
Get-NetIPConfiguration
```
<img width="494" alt="Screen Shot 2023-02-04 at 12 26 46 PM" src="https://user-images.githubusercontent.com/60114072/216781066-acf2ba7c-a79b-469f-9ee5-c6c47b4d336c.png">

### Install ADDS (Active Directory Domain Service)
* https://www.dell.com/support/kbdoc/en-us/000121955/installing-active-directory-domain-services-and-promoting-the-server-to-a-domain-controller
* https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-aduser?view=windowsserver2022-ps
* https://techexpert.tips/powershell/powershell-create-domain-user-account/
```
Add-WindowsFeature AD-Domain-Services
Install-ADDSForest -DomainName sarah.local -InstallDNS
```
* You will be prompted to enter your password, do so, then press A, your vm will then restart and when you are returned to the log in page, you should see your name infront of the deployer user
<img width="488" alt="Screen Shot 2023-02-04 at 1 02 21 PM" src="https://user-images.githubusercontent.com/60114072/216782568-3a84afdd-2d71-47ff-86c1-75a18aff6d07.png">

* To Add a domain admin user
* Log into deployer user
* Open powershell, run as administrator
```
New-ADUser -Name sarah-adm -AccountPassword(Read-Host -AsSecureString "InputPassword") | Enable-ADAccount
Add-ADGroupMember -Identity "Domain Admins" -Members sarah-adm
```
<img width="851" alt="Screen Shot 2023-02-04 at 1 18 29 PM" src="https://user-images.githubusercontent.com/60114072/216783155-63ecc9ab-8062-46df-b956-5b1f22978d60.png">

### Install DNS
* https://www.dell.com/support/kbdoc/en-us/000121323/how-to-install-dns-server#:~:text=1.,Enter%20to%20install%20DNS%20Server.
* https://learn.microsoft.com/en-us/powershell/module/dnsserver/set-dnsserverprimaryzone?view=windowsserver2022-ps
* https://learn.microsoft.com/en-us/powershell/module/dnsserver/add-dnsserverprimaryzone?view=windowsserver2022-ps
* https://learn.microsoft.com/en-us/powershell/module/dnsserver/add-dnsserverresourcerecordptr?view=windowsserver2022-ps
```
Add-DnsServerPrimaryZone -NetworkID 10.0.17.0/24 -ZoneFile “10.0.17.4.in-addr.arpa.dns”

Add-DnsServerResourceRecordA -Name "vcenter" -ZoneName "sarah.local" -AllowUpdateAny -IPv4Address "10.0.17.3" 
Add-DnsServerResourceRecordPtr -Name "vcenter" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -PtrDomainName "sarah.local"

Add-DnsServerResourceRecordA -Name "480-fw" -ZoneName "sarah.local" -AllowUpdateAny -IPv4Address "10.0.17.2" 
Add-DnsServerResourceRecordPtr -Name "480-fw" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -PtrDomainName "sarah.local"

Add-DnsServerResourceRecordA -Name "xubuntu-wan" -ZoneName "sarah.local" -AllowUpdateAny -IPv4Address "10.0.17.100" 
Add-DnsServerResourceRecordPtr -Name "xubuntu-wan" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -PtrDomainName "sarah.local"

Add-DnsServerResourceRecordPtr -Name "dc1" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -PtrDomainName "sarah.local"

Get-DnsServerResourceRecord -ZoneName sarah.local -RRType A | Format-Table
Get-DnsServerResourceRecord -ZoneName 17.0.10.in-addr.arpa -RRType PTR | Format-Table
```
<img width="786" alt="Screen Shot 2023-02-04 at 5 42 49 PM" src="https://user-images.githubusercontent.com/60114072/216792531-cbf3214b-98af-405f-bc68-85292d952d98.png">

```
Add-DnsServerForwarder -IPAddress 8.8.8.8 -PassThru
Test-DnsServer -IPAddress 10.0.17.4 -ZoneName "sarah.local"
```
<img width="600" alt="Screen Shot 2023-02-04 at 5 57 10 PM" src="https://user-images.githubusercontent.com/60114072/216792993-1a18a98c-3313-4d2b-9536-ed146469a5bc.png">

### Enable Remote Desktop via Powershell
* https://pureinfotech.com/enable-remote-desktop-powershell-windows-10/
```
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server'-name "fDenyTSConnections" -Value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

### Install DHCP Services
* Switch from deployer user to Administrator user account to install DHCP
* https://malwaremily.medium.com/install-ad-ds-dns-and-dhcp-using-powershell-on-windows-server-2016-ac331e5988a7
```
Install-WindowsFeature DHCP -IncludeManagementTools
netsh dhcp add securitygroups
Restart-Service dhcpserver
Add-DHCPServerv4Scope -Name “Scope” -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active
Set-DHCPServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain sarah.local -DnsServer 10.0.17.4 -Router 10.0.17.2
Add-DhcpServerInDC -DnsName sarah.local -IPAddress 10.0.17.4
Get-DhcpServerv4Scope
Get-DhcpServerInDC
Restart-Service dhcpserver
```
<img width="751" alt="Screen Shot 2023-02-05 at 1 03 41 PM" src="https://user-images.githubusercontent.com/60114072/216836845-59b178de-67eb-4235-a4e5-250bbb4a93d1.png">

## Troubleshooting to get Demo video to work
* Open xubuntu wan, edit wired connection, edit DNS server and search domains to match image
<img width="595" alt="Screen Shot 2023-02-07 at 1 21 50 PM" src="https://user-images.githubusercontent.com/60114072/217332279-5e74f8c2-8ad2-4fd7-9b9f-fbaf9dafae14.png">

* on xubuntu-wan
* I can log onto VMware via https://10.0.17.3, but not via https://vcenter.sarah.local, this needs to be fixed
<img width="560" alt="Screen Shot 2023-02-07 at 1 25 40 PM" src="https://user-images.githubusercontent.com/60114072/217333061-316fd2ec-0d64-4097-bdfd-f8fd81d597a4.png">

* on dc1
* In an attempt to fix that, I opened server manager, clicked add roles and features, and on features, I clicked the check box next to AD DS Tools
<img width="798" alt="Screen Shot 2023-02-07 at 1 32 00 PM" src="https://user-images.githubusercontent.com/60114072/217334464-591e1380-30e9-4a8d-9aeb-aa722f4b73df.png">

* To create the enterprise user, I clicked on AD DS, right clicked on dc1, and selected ```Active Directory Users and Computers```, right click sarah.local, select users, right click on sarah-adm, select add to group, add sarah-adm to Enterprise Admins, after creating the account, click on sarah-adm go to properties, and click the check box next to unlock account, then scroll down in the account options box and unclick account is disabled, click apply 
<img width="756" alt="Screen Shot 2023-02-07 at 10 00 35 PM" src="https://user-images.githubusercontent.com/60114072/217417755-626e0df4-08ab-47fb-84cb-c1ca934a77bb.png">
<img width="411" alt="Screen Shot 2023-02-07 at 10 28 10 PM" src="https://user-images.githubusercontent.com/60114072/217421765-085bf767-d4a0-45fb-8e05-d12a2dedcf88.png">

* Fixing DNS
* In dc1, open server manager, click on DNS, right click on dc1, click DNS manager, go to reverse lookup zones and delete all 4 PTR records, then go to forward lookup zones, click on the A records highlighted below and click the check box next to update associated PTR records, and click apply
![image](https://user-images.githubusercontent.com/60114072/217550472-7cc58c3b-ff65-40d2-a43f-4115a6802d52.png)
* Your new PTR record should look like these
![image](https://user-images.githubusercontent.com/60114072/217550776-459fe32b-9c0c-4a9e-a960-b2757f849433.png)

* Also in server manager, click on the flag in the right hand corner and take care of all issues there, in my case I needed to complete the dhcp installation


# Demo Video Commands
* On xubuntu-wan, ssh into deployer user on dc1
```
ssh deployer@dc1
hostname
ipconfig
ping champlain.edu
```
* on xubuntu-wan
```
ip a
nslookup sarah.local
ping -c 1 480-fw
nslookup 10.0.17.3
nslookup dc1

ssh sarah-adm@sarah@dc1
whoami
Get-DnsServerResourceRecord -ZoneName sarah.local -RRType A | Format-Table
Get-DnsServerResourceRecord -ZoneName 17.0.10.in-addr.arpa -RRType PTR | Format-Table
Get-DhcpServerv4Scope
```