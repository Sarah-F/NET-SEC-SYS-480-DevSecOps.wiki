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
### Downloading isos to ESXi
* Go to the ESXi server page
* Open cmd prompt and ssh into ESXi server, then cd into the isos folder you made
```
ssh root@192.168.7.31
cd vmfs/volumes/datastore1-super21/isos
wget http://192.168.3.120:8000/xubuntu-22.04.1-live-server-amd64.iso
```
* Open a new chrome page and go to 192.168.3.120:8000, and wget ubuntu-22.04.1-liver-server-adm64.iso
<img width="911" alt="Screen Shot 2023-02-13 at 7 42 43 PM" src="https://user-images.githubusercontent.com/60114072/218608544-e27b3453-1502-4b99-966b-52e21f5aa64d.png">

### Creating an xubuntu base vm
* Click virtual machines on the navigator menu
* Click Create / Register VM, make sure the configuration matches the images below
  * 1 Select creation type
<img width="941" alt="Screen Shot 2023-02-13 at 7 47 04 PM" src="https://user-images.githubusercontent.com/60114072/218609132-3756cddb-3ab8-4347-9cdd-c906f61b5456.png">
  * 2 Select a name and guest OS
<img width="939" alt="Screen Shot 2023-02-13 at 7 51 32 PM" src="https://user-images.githubusercontent.com/60114072/218609736-87a30908-a165-4064-85d0-ad9142541af6.png">

  * 3 Select storage
<img width="941" alt="Screen Shot 2023-02-13 at 7 51 53 PM" src="https://user-images.githubusercontent.com/60114072/218609769-ff39d197-4b7f-4ca3-84e5-a82d87f2866b.png">

  * 4 Customize settings
    * CPU: 2
    * Memory: 2 GB
    * Hard disk: 20 GB
    * Disk provisioning: Thin provisioned
    * Network Adapter 1: VM Netowrk
    * CD/DVD Drive: Datastore ISO file
      * You will be brought back to the isos file, select datastore1-super21, click isos, look for the xubuntu-live-server iso, then click select
<img width="717" alt="Screen Shot 2023-02-13 at 7 53 58 PM" src="https://user-images.githubusercontent.com/60114072/218610062-fb2e9152-a83e-49a0-a5c5-71ac340693ff.png">

<img width="940" alt="Screen Shot 2023-02-13 at 7 54 29 PM" src="https://user-images.githubusercontent.com/60114072/218610103-d60ec969-982a-49d3-8688-efceb01bbf4f.png">
<img width="937" alt="Screen Shot 2023-02-13 at 7 54 43 PM" src="https://user-images.githubusercontent.com/60114072/218610136-d2f71e01-3c93-4ff4-b7bc-3d149c626e6a.png">

* Click next, then finish
* You should now see the new virtual machine you made in your virtual machines page
<img width="1318" alt="Screen Shot 2023-02-13 at 7 56 43 PM" src="https://user-images.githubusercontent.com/60114072/218610394-e321430d-01e4-4b44-b91c-c6870f4dbece.png">

* Click on the xubuntu-base vm and click power on, then click console, and select open console in new tab

* Xubuntu set up wizard:
  * Select English
<img width="785" alt="Screen Shot 2023-02-13 at 8 02 20 PM" src="https://user-images.githubusercontent.com/60114072/218611175-d19d29bb-a156-4977-84c5-3f683f002ada.png">

  * Continue without updating  (Go with defaults)
<img width="831" alt="Screen Shot 2023-02-13 at 8 03 51 PM" src="https://user-images.githubusercontent.com/60114072/218611386-3eaa2ce2-bd81-4f1d-80ce-fa3f78614910.png">

  * Keyboard Configuration  (Go with defaults)
<img width="840" alt="Screen Shot 2023-02-13 at 8 04 24 PM" src="https://user-images.githubusercontent.com/60114072/218611465-97b0a8dd-dac4-431c-9c97-afbc3115c045.png">

  * Choose type of install (Go with defaults)
<img width="843" alt="Screen Shot 2023-02-13 at 8 05 14 PM" src="https://user-images.githubusercontent.com/60114072/218611580-d77e7214-1890-47cf-88c9-3cdae4f060cd.png">

  * Network Connections (Go with defaults)
<img width="849" alt="Screen Shot 2023-02-13 at 8 05 49 PM" src="https://user-images.githubusercontent.com/60114072/218611678-67a98aa3-2b04-4626-8dee-398d880e0951.png">

  * Configure Proxy (Go with defaults)
<img width="864" alt="Screen Shot 2023-02-13 at 8 07 28 PM" src="https://user-images.githubusercontent.com/60114072/218611892-384dcf34-85b7-4a3b-b76c-d155eab5cba3.png">

  * Configure archive mirror (Go with defaults)
<img width="838" alt="Screen Shot 2023-02-13 at 8 08 00 PM" src="https://user-images.githubusercontent.com/60114072/218611967-672cb2a0-c2bd-4f75-81ef-6fc377bb439d.png">

  * Guided storage configuration (Go with defaults)
<img width="431" alt="Screen Shot 2023-02-13 at 8 08 28 PM" src="https://user-images.githubusercontent.com/60114072/218612039-f66ac99c-2430-40b3-b8bd-7c5276f13a8a.png">

  * Storage Configuration (Go with defaults)
<img width="568" alt="Screen Shot 2023-02-13 at 8 09 35 PM" src="https://user-images.githubusercontent.com/60114072/218612171-25e4899a-b0a9-4ed8-9480-a83ef515de61.png">

    * Pop-up message after Storage configuration, click yes
<img width="516" alt="Screen Shot 2023-02-13 at 8 10 11 PM" src="https://user-images.githubusercontent.com/60114072/218612249-6d4aec34-e0aa-4ee6-b34b-48015dbf8f52.png">

  * Profile Set-up (configure to look like image below)
![image](https://user-images.githubusercontent.com/60114072/218775664-6bf8eb49-c5ee-4c26-9795-23bf58b437e7.png)

  * SSH Setup (Select Install OpenSSH server)
<img width="754" alt="Screen Shot 2023-02-13 at 8 12 56 PM" src="https://user-images.githubusercontent.com/60114072/218612581-14ab9980-d47f-4085-88e3-bb75445e28bf.png">

  * Third-Party drivers (click continue)
<img width="865" alt="Screen Shot 2023-02-13 at 8 15 56 PM" src="https://user-images.githubusercontent.com/60114072/218612942-08aed617-5060-4036-aefb-8979a723d9e8.png">

  * Featured Server Snaps (click done, don't install any)
<img width="870" alt="Screen Shot 2023-02-13 at 8 16 39 PM" src="https://user-images.githubusercontent.com/60114072/218613027-de26e29b-e707-4894-afba-48684ca4529c.png">

  * Install Complete (Reboot now)
![image](https://user-images.githubusercontent.com/60114072/218776249-2ec06ae8-e59c-43c4-9c68-c3f320468473.png)

* After install, disable IPv6, in xubuntu-base
```
sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.lo.disable_ipv6=1
```
![image](https://user-images.githubusercontent.com/60114072/218777165-020c6248-d464-49e5-95cd-2316740a9435.png)

### Run the script linked below to prepare ubuntu vm for linked cloning, to run the script follow the steps below
```
sudo -i
wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-server.sh
```
![image](https://user-images.githubusercontent.com/60114072/218780400-e059017b-f231-4085-9adc-81fba545dccb.png)

```
ls
cat ubuntu-server.sh
ls -l
chmod +x ubuntu-server.sh
./ubuntu-server.sh
~ When you get to the purple daemons page just press enter
ls
```

* Remove everything except snap
```
rm ubuntu-server.sh
ls
shutdown
```
![image](https://user-images.githubusercontent.com/60114072/218783260-3ec480cc-f69d-4ac5-9637-cef9ee770e1b.png)

* Return to the ESXi server page, right click on xubuntu-base, select edit settings, go to the CD/DVD Drive tab and change it from Datastore ISO file to Host device, and make sure that there is no check mark in the connect box, click save
![image](https://user-images.githubusercontent.com/60114072/218783982-810e4305-b71e-4399-a37e-e172d620245a.png)

* Right click on xubuntu-base on the navigator menu, select snapshots, then select take snapshot, name the snapshot Base-xubuntu-base
![image](https://user-images.githubusercontent.com/60114072/218784135-ccdc3f7a-f312-4378-b0c8-76424feb6270.png)

* Go to vsphere(htpps://vcenter.sarah.local) in xubuntu-wan, move the new xubuntu-base vm to the BASEVM folder.
![image](https://user-images.githubusercontent.com/60114072/218791159-3837d5cf-ea57-4420-a50d-333788e99684.png)
![image](https://user-images.githubusercontent.com/60114072/218791290-e8737c27-6a80-4932-8e72-c911488a09ef.png)

### Creating Production VM of xubuntu-base
* Go to xubuntu-wan, open terminal
```
pwsh
$vcenter="vcenter.sarah.local"
Connect-VIServer -server $vcenter
nano awxCloner.ps1
~ Copy and paste from github
ls -l
./awxCloner.ps1
Get-VM
```
![image](https://user-images.githubusercontent.com/60114072/218800880-42e848bf-efa9-43fb-8d76-ca1f33e88f42.png)
![image](https://user-images.githubusercontent.com/60114072/218800812-64edc7e1-684d-4856-8f5c-5e2b7b37ae2c.png)

* Go to vsphere(htpps://vcenter.sarah.local) in xubuntu-wan, move the new awx vm to the PROD folder.
![image](https://user-images.githubusercontent.com/60114072/218801439-557e8264-9243-481f-ad1f-96c16a462e7b.png)

# Milestone 4 Proof
* 4.1 Proof: Show the Active Directory based SSO login banner in the upper right corner of vcenter
![image](https://user-images.githubusercontent.com/60114072/218801695-41d803bd-273e-4b72-adeb-ba573eca9725.png)

* 4.2 Proof: Show the extracted base VMs from vyos, dc1 and xubuntu.  Show the code you used to perform that extraction with a sample run.
* IN xubuntu-wan, in terminal
```
pwsh
$vcenter="vcenter.sarah.local"
Connect-VIServer -server $vcenter
nano cloner.ps1
~ add the following line to cloner.ps1: cloner -shallBeCloned "480-fw" -baseVm "Base-vyos-fw" -newVMName "demoClone"
./cloner.ps1
```

* 4.3 Proof: Show the awx linked clone.  It should pick up a DHCP ip address on 480-WAN
* Show ubuntu-base image
* open awx
```
ip a
```
![image](https://user-images.githubusercontent.com/60114072/218804758-07e5afbd-a79b-45c2-830d-2f9639699f18.png)
