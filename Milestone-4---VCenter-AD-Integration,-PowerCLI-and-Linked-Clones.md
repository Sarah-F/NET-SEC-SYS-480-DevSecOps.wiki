# Milestone 4 - VCenter AD Integration, PowerCLI and Linked Clones

# Milestone 4.1 Active Directory LDAPs SSO Provider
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
![image](https://user-images.githubusercontent.com/60114072/217578340-202e4afb-70ec-48e3-bcbe-60a4bdf484ee.png)

* To reboot vcenter without pressing the power button, go to the https://vcenter.sarah.local:5480, this is the vcenter management/settings page, click actions, click reboot
![image](https://user-images.githubusercontent.com/60114072/217585737-24644544-b195-47fe-8798-60a0d6d60837.png)
* The reboot should take a while, so move on to the next step while you wait
* After reboot, your vcenter Active Directory Domain Page should look like the image below
![image](https://user-images.githubusercontent.com/60114072/217592945-c0706867-41ad-4f27-aabf-d9aefbd209bc.png)


* Go back to dc1, go to server manager
* Click on AD DS, right click on dc1, and select Active Directory Users and Computers, right click sarah.local, click new, click Organizational Unit, name the OU "480", click ok
![image](https://user-images.githubusercontent.com/60114072/217588560-c87b0acb-8975-45df-b77f-4c74a7807aae.png)
![image](https://user-images.githubusercontent.com/60114072/217588896-76c5f436-5839-44ec-9f73-1b1fbdc84c41.png)

* Right click on 480 (the new OU), click new, click organizational unit (again), name it Accounts, click ok
![image](https://user-images.githubusercontent.com/60114072/217589298-100f368f-ddf6-452f-8e9e-e6054620aefb.png)

* Right click on accounts (the new sub-OU), click new, click organizational unit (again), name it ServiceAccounts, click ok
![image](https://user-images.githubusercontent.com/60114072/217589532-53e9c429-43a8-4b92-8d9b-2505cda62641.png)

* Right click on ServiceAccounts (the new sub-sub-OU), click new, click user, configure it to look like the image below
![image](https://user-images.githubusercontent.com/60114072/217589777-d2e14906-d354-4ff6-9fc0-4b8fea52ea1f.png)
![image](https://user-images.githubusercontent.com/60114072/217590186-bc300e02-8d5f-4ee4-b6dd-4ece46ce67e2.png)
![image](https://user-images.githubusercontent.com/60114072/217590361-34ff5949-fa66-4308-892d-dda263161390.png)

* Right click on vcenterldap, click properties, in description type "ldap binding for vcenter active directory sso", click apply, click ok
![image](https://user-images.githubusercontent.com/60114072/217591105-62212bb2-6e0d-406c-a159-7806e45e7939.png)

### Grabbing the domain controller
* Reboot dc1
* open a terminal window on xubuntu-wan
```
openssl s_client -connect dc1.sarah.local:636 -showcerts </dev/null 2>/dev/null | openssl x509 > cert.pem
```
* That didn't work, I tried removing the certificate authority and rerunning the Adcs commands, but was unsuccessful, so I removed the new certificate I made and created a new one via the GUI (Server Manager)
* The image below is the error I got when running the openssl command
<img width="576" alt="Screen Shot 2023-02-11 at 4 02 47 PM" src="https://user-images.githubusercontent.com/60114072/218281071-3af6c228-7ca5-4a5f-a3bf-d902d8fcaf3e.png">


##### To Remove AD CS
* In Server Manager, click manage, select remove roles and features, in the server roles section of the wizard click/remove Active Directory Certificate Services, go through the wizard
![image](https://user-images.githubusercontent.com/60114072/217601207-8ffb6240-c2d3-4c60-88bf-0c62d707eafc.png)

##### To re-add AD CS
* In Server Manager, click manage, select add roles and features, in the server roles section of the wizard click Active Directory Certificate Services, go through the wizard
* Reboot after removing AD CS
* In the menu bar of the Server Manager, click the new AD CS tab, click on the flag in the righthand corner, and click Configure Active Directory Certificate Services
![image](https://user-images.githubusercontent.com/60114072/217602692-a27f09d7-6276-45eb-9c33-241e28559ddd.png)

* Wizard Setup
![image](https://user-images.githubusercontent.com/60114072/217602892-2b6e3864-dd9f-4e6b-b7d8-a9ef8951a376.png)
![image](https://user-images.githubusercontent.com/60114072/217602945-671ea358-cf2d-4185-b353-b37e4c8c13de.png)
![image](https://user-images.githubusercontent.com/60114072/217602977-a763b493-4184-43b3-922f-302d736e2449.png)
![image](https://user-images.githubusercontent.com/60114072/217603068-3c77f047-c421-4979-b87e-58e2ef0a55bb.png)
![image](https://user-images.githubusercontent.com/60114072/217603108-8ec57389-9168-40f9-ac71-4855d79b95f5.png)
![image](https://user-images.githubusercontent.com/60114072/217603203-c2b01080-618d-41ec-a98a-b508d87ad9be.png)
![image](https://user-images.githubusercontent.com/60114072/217603246-6e7604d5-0d7c-4339-802a-832def23a8fe.png)
![image](https://user-images.githubusercontent.com/60114072/217603305-81d2d02e-77a7-44d1-aee9-bdb0bd919bd4.png)
![image](https://user-images.githubusercontent.com/60114072/217603376-eb3fb2f0-6773-4e0c-91d8-d68a35d8c9af.png)

* Click on AD CS, right click on dc1 and select certificate authority, you can see the certificate you just made
![image](https://user-images.githubusercontent.com/60114072/217603546-a57eb576-7a96-4b28-8c0b-b7e908db0fa6.png)

### Grabbing the domain controller (Again)
* NOTE: Time fixed the problem I had with the ADCS, so if you get the error message I got, try waiting a couple hours and retry the openssl command
* Reboot dc1
* open a terminal window on xubuntu-wan
```
openssl s_client -connect dc1.sarah.local:636 -showcerts </dev/null 2>/dev/null | openssl x509 > cert.pem
cat cert.pem
```
<img width="501" alt="Screen Shot 2023-02-11 at 4 05 42 PM" src="https://user-images.githubusercontent.com/60114072/218281138-ee72afb6-c652-4eeb-aa11-d0fa91905e8c.png">

### Moving names domain user into the new OU
* Go back to dc1
* Click on AD DS, right click on dc1, and select Active Directory Users and Computers, click sarah.local, click users, move sarah-adm to the Accounts OU
<img width="752" alt="Screen Shot 2023-02-11 at 4 13 35 PM" src="https://user-images.githubusercontent.com/60114072/218281422-d14dfc3f-a11a-4fa9-b583-252312f903ea.png">

* Right click on the Accounts, click new, click group (again), name it vcenter-admins, click ok
<img width="615" alt="Screen Shot 2023-02-11 at 4 19 13 PM" src="https://user-images.githubusercontent.com/60114072/218281592-dc1f2061-fc66-4031-865a-916544cdd620.png">

* Right click on vcenter-admins, select properties, select members, click add, add sarah-adm
![image](https://user-images.githubusercontent.com/60114072/218486687-691da859-0079-4833-b675-2fb4315ffa4e.png)

* Click View, select advanced features
<img width="466" alt="Screen Shot 2023-02-11 at 4 38 21 PM" src="https://user-images.githubusercontent.com/60114072/218282223-11a742e3-b7e9-4075-b6bf-d4a9a7e33ebb.png">

### Configuring a secondary SSO provider in vsphere
* Go to xubuntu-wan, open vsphere (https://vcenter.sarah.local)
* On xubuntu-wan, in vsphere, go back to the main page, click  on the menu button in the top-left-hand corner, click administration
* In Administration, scroll down to Single Sign On, select configuration, and click Identity Source, click add
  * Identity Source Type: Active Directory over LDAP
* Make sure the settings match the images below, click add
<img width="841" alt="Screen Shot 2023-02-11 at 4 46 39 PM" src="https://user-images.githubusercontent.com/60114072/218282479-cac5c036-b84e-4256-8338-2225beb4f8a9.png">
<img width="838" alt="Screen Shot 2023-02-11 at 4 47 31 PM" src="https://user-images.githubusercontent.com/60114072/218282495-4564502b-f861-4cfa-9fdf-8fe6d49809a8.png">

* (To add the user we just made to the Administrators group) In the Administration menu, under Single Sign On, select Users and Groups
<img width="579" alt="Screen Shot 2023-02-11 at 4 49 42 PM" src="https://user-images.githubusercontent.com/60114072/218282562-ac92ecd2-2e08-4901-9d9d-3a4361efa0d1.png">
* In the Users and Groups page, select groups, select Administrators, click add members 
  * In Add Members, click add members, and entered vcenter-admins in the second line of the add members entry and clicked save
![image](https://user-images.githubusercontent.com/60114072/218343012-e0fd7a86-55c9-4dfb-89c0-e0edc2b9c6e7.png)
![image](https://user-images.githubusercontent.com/60114072/218343079-4fad4994-4e99-4211-858c-c408684679cb.png)

* Log out and log back into vsphere (https://vcenter.sarah.local) with your new user
![image](https://user-images.githubusercontent.com/60114072/218488114-a95d7137-499f-41a2-bdfd-467c0f92a921.png)
![image](https://user-images.githubusercontent.com/60114072/218487839-c91b3be3-7b2c-4b77-bffc-2517ff41edb3.png)

# Milestone 4.2 Powershell, PowerCLI and Our First Clone

* https://greenmountaincyber.com/docs/topics/vmware/powercli/xubuntu-dependencies

## Xubuntu dependencies for powercli and ansible
* In xubuntu-wan, open command prompt
### Ansible Dependencies
```
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version

cat >> ~/.ansible.cfg << EOF                                                               
[defaults]
host_key_checking = false
EOF
```
### PowerCLI Dependencies
#### Powershell Snap
```
sudo snap install powershell --classic
pwsh
Write-Host $PSVersionTable
```
![image](https://user-images.githubusercontent.com/60114072/218343188-518516cc-364f-4015-9ec6-ff6cf4380547.png)

#### PowerCLI Libraries
```
Install-Module VMware.PowerCLI -Scope CurrentUser
Get-Module VMware.PowerCLI -ListAvailable
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false
```

#### Connect to vcenter
```
$vcenter="vcenter.sarah.local"
Connect-VIServer -server $vcenter
```
* Enter your new credentials (sarah-adm@sarah.local)
![image](https://user-images.githubusercontent.com/60114072/218489211-4fabf953-a8d0-4dda-9d38-56ccdde3cfc7.png)

* To see your vms
```
Get-VM
```

### Extracting Base Snapshots from VMs and Turning them into Standalone VMs for use
* To set a variable as a vm
```
$vm = Get-VM -Name dc1
$vm
$snapshot = Get-Snapshot -VM $vm -Name "Base-dc1"
Get-VMHost
$vmhost = Get-VMHost -Name "192.168.7.31"
$vmhost
Get-DataStore
$ds = Get-DataStore -Name "datastore1-super21"
$ds
```
![image](https://user-images.githubusercontent.com/60114072/218343994-d80f9cb4-ecf3-434d-bb33-678d51c3a53b.png)
![image](https://user-images.githubusercontent.com/60114072/218344042-a30e944e-4c8a-4a08-b9d4-526e8b8187c8.png)
![image](https://user-images.githubusercontent.com/60114072/218344093-d884004d-fe6c-43dd-934e-e3dc07db0a73.png)

* Create Linked Clone
```
$linkedClone = "{0}.linked" -f $vm.name
$linkedClone
$linkedVM = New-VM -LinkedClone -Name $linkedClone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
```
![image](https://user-images.githubusercontent.com/60114072/218344318-4c9ced4b-7303-4d17-9f10-4312b968acbd.png)

```
$newvm = New-VM -Name "server.2019.gui.base" -VM $linkedVM -VMHost $vmhost -Datastore $ds
$newvm
$newvm | New-Snapshot -Name "Base"
Get-VM
$linkedvm | Remove-VM
Get-VM
```
![image](https://user-images.githubusercontent.com/60114072/218344789-f95ea3e4-8aab-4c03-a9d9-ed4d35b642c2.png)

* Script created to do this for the rest of the vms
  * Before entering the script, do the following if you haven't already done so (you need to be in PS /home/user3 before executing the script/cloning)
```
pwsh
$vcenter="vcenter.sarah.local"
Connect-VIServer -server $vcenter
```
```
nano cloner.ps1
~ Copy and paste from github
~ sudo chown user3:user3 cloner.ps1 (before doing this do an ls -l to make sure that the file privillages are user3, only do this if privalleges are root to fix the issue)
./cloner.ps1
~ Comment out 480-fw line for xubuntu-wan line (instructions in script)
Get-VM
```
![image](https://user-images.githubusercontent.com/60114072/218490547-516e082e-b272-48a9-8ccd-908b62faa0bd.png)

# Milestone 4.3 Ubuntu Server Base VM and Linked Clone
## Commit An Organization
* In xubuntu-wa, in vsphere (https://vcenter.sarah.local, click on the menu bars in the top left-hand corner and select inventory
<img width="204" alt="Screen Shot 2023-02-13 at 7 17 17 PM" src="https://user-images.githubusercontent.com/60114072/218605375-7d93316e-66f8-463b-b7ba-ae688f028068.png">

<img width="1342" alt="Screen Shot 2023-02-13 at 7 17 06 PM" src="https://user-images.githubusercontent.com/60114072/218605348-d0a224f6-6315-47a8-aebe-61942eb3c304.png">

* Right click on 480-DevOps-DataCenter, select new folder, select new vm and template editor, name it PROD
<img width="799" alt="Screen Shot 2023-02-13 at 7 24 44 PM" src="https://user-images.githubusercontent.com/60114072/218606251-d74f1660-a60a-4ed5-abd5-760d44bc044c.png">
<img width="801" alt="Screen Shot 2023-02-13 at 7 20 42 PM" src="https://user-images.githubusercontent.com/60114072/218605784-8fc5a70c-3354-4e0c-99c3-a0a9b7d62334.png">

* Right click on 480-DevOps-DataCenter, select new folder, select new vm and template editor, name it BASEVM, move the base vms into the BASEVM folder and the original vms in the PROD folder
<img width="619" alt="Screen Shot 2023-02-13 at 7 26 37 PM" src="https://user-images.githubusercontent.com/60114072/218606467-6e20ec68-0dde-467e-9046-d114b36800c5.png">

## Creating Ubuntu Server base-vm
* https://greenmountaincyber.com/docs/topics/vmware/base-vms/ubuntu-server


https://greenmountaincyber.com/docs/topics/vmware/base-vms/ubuntu-server 
