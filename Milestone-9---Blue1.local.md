# Milestone 9 - Blue1.local
## Prerequisites
* Create the following Base VMs
  * ServerCore 2019
  * Windows 10 LTSC
* Ensure both are sysprepped and have SSH Server and VMWare Tools installed

### Downloading isos to ESXi
* Open cmd prompt and ssh into ESXi serve, then cd into the isos folder you made
```
ssh root@192.168.7.31
cd vmfs/volumes/datastore1-super21/isos
wget http://192.168.3.120:8000/SW_DVD5_WIN_ENT_LTSC_2019_64BIT_English_-2_MLF_X22-05056.ISO
wget http://192.168.3.120:8000/SW_DVD9_Win_Server_STD_CORE_2019_1909.4_64Bit_English_DC_STD_MLF_X22-29333.ISO
```
### Creating Windows 10 LTSC base vm
* On the ESXi host, select Create/Register VM
  * 1.Select creation type image

![image](https://user-images.githubusercontent.com/60114072/230095862-031f72cd-e4d3-4072-9d5b-e502e00cfbe6.png)

  * 2.Select a name and guest OS image

![image](https://user-images.githubusercontent.com/60114072/230096748-0590a4b1-3aa8-4a15-b6c7-496853b0c75f.png)

  * 3.Select storage image:

![image](https://user-images.githubusercontent.com/60114072/230096491-df961db7-88a6-4ba5-b15a-9db8700f94c5.png)

  * 4.Customize settings
    * Hard disk: open drop down
      * Disk provisioning: Thin provisioned
    * Network Adapter 1: VM Network
    * CD/DVD Drive: Datastore ISO file
      * You will be brought back to the isos file, select datastore1-super21, click isos, look for the windows 10 LTSC iso, then click select

![image](https://user-images.githubusercontent.com/60114072/230096244-5b1cc1cf-6207-4987-a304-8e3facc4a5a9.png)
![image](https://user-images.githubusercontent.com/60114072/230096427-90b555a2-0e83-4784-be4d-28d389c377c5.png)
![image](https://user-images.githubusercontent.com/60114072/230096378-7eca785d-d576-4cff-9bce-807f1942807b.png)

### Creating server core 2019 base vm
* On the ESXi host, select Create/Register VM
  * 1.Select creation type image

![image](https://user-images.githubusercontent.com/60114072/230093223-f064bd45-14f9-43c6-b5c3-91f79bd49945.png)

  * 2.Select a name and guest OS image

![image](https://user-images.githubusercontent.com/60114072/230093504-39366747-a1a8-42ae-bb08-2423ffef166d.png)

  * 3.Select storage image:

![image](https://user-images.githubusercontent.com/60114072/230093612-5d971161-6d6a-4105-aecc-38fda751a6f5.png)

  * 4.Customize settings
    * Hard disk: open drop down
      * Disk provisioning: Thin provisioned
    * Network Adapter 1: VM Network
    * CD/DVD Drive: Datastore ISO file
      * You will be brought back to the isos file, select datastore1-super21, click isos, look for the windows server core 2019 iso, then click select
![image](https://user-images.githubusercontent.com/60114072/230095099-a19a4220-9a20-4e83-aec1-5f66307563db.png)
![image](https://user-images.githubusercontent.com/60114072/230095157-282de074-fa9e-4a05-b710-e008c8a9c446.png)
![image](https://user-images.githubusercontent.com/60114072/230094855-a52646f3-ce7c-460f-a819-c5688c0d9bfe.png)


### Windows 10 LTSC Base Windows Boot Manager (DO SIMULTANEOUSLY WITH SERVER CORE 2019 SET UP)
* After booting up, click next (at the language page), then click install now

* Select Windows 10 Enterprise LTSC click next
![image](https://user-images.githubusercontent.com/60114072/230099500-e81192d3-d50c-4ed6-9d80-e69e4d6a6a67.png)

* Accept terms and conditions, click next
* Select Custom Install
![image](https://user-images.githubusercontent.com/60114072/230098946-9f1c7c13-5ca7-4987-b3d6-d0a48bb04abc.png)

* Select Drive 0, click next

![image](https://user-images.githubusercontent.com/60114072/230099893-a45ac9e0-dc6b-4bcf-a4ac-15dd65f860e8.png)

* Windows will now install, this will take a minute or so, then the vm will reboot and you will be led to a page select keyboard layout, just press control + shift + f3, and you will be led to sysprep audit mode

* The next thing you should see is the page in the image below
![image](https://user-images.githubusercontent.com/60114072/230104909-bb50a484-df22-45dc-85ba-87ec00d1e6a3.png)

* In sysprep mode do the following
  * Change timezone to EST (your current time zone)
  * Click settings, click home, click Update and Securitu, 




### Server Core 2019 Base Windows Boot Manager (DO SIMULTANEOUSLY WITH WINDOWS 10 LTSC SET UP)
* After booting up, click next (at the language page), then click install now

* Select Windows Server 2019 Standard, click next
![image](https://user-images.githubusercontent.com/60114072/230107159-c8b5d8d0-4042-4aa8-b85f-58d7af8ed32f.png)

* Accept terms and conditions, click next
* Select Custom Install
![image](https://user-images.githubusercontent.com/60114072/230098946-9f1c7c13-5ca7-4987-b3d6-d0a48bb04abc.png)

* Select Drive 0, click next
![image](https://user-images.githubusercontent.com/60114072/230099020-b21185f6-70b8-4400-a19b-fbfadde1bee3.png)

* Windows will now install, this will take a minute or so, then the vm will reboot and you will be led to a command prompt with a page asking for 
you to enter your new password for the administrator account, create one

* Then type the following commands
```
Open up a powershell window in admin mode
sconfig
5
M
9
~ change time zone to Eastern Time (US & Canada), click ok, click ok again
6
~ A new cmd prompt page will open
A
A
Repeat the sconfig, 6, and A's untill you have no more applicable updates, a message to restart the computer will appear to complete the updates, click yes
```
## Installing VMware tools on domain controller
* Go back to the ESXi page, right click on the vms you made, select Guest OS, click install VMware Tools
<img width="880" alt="Screen Shot 2023-04-05 at 8 44 00 PM" src="https://user-images.githubusercontent.com/60114072/230244669-6c2807f0-a14e-4983-b778-c2c262810944.png">

* Open the win10 vm, click the windows icon, select windows system, select file explorer, select DVD Drive (D:) VMware tools, click on setup64, A VMWare tools wizard should appear, click next, select typical, select install, select finish, then you will be asked to reboot.

* Open the server core vm, exit out of sconfig
```
D:
setup64.exe
```


### More Sysprep
#### server-core-2019-base
In server-core-2019-base, open powershell, run as admin
```
powershell
wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/windows-prep.ps1 -Outfile windows-prep.ps1
notepad .\windows-prep.ps1
```
* Edit the file to match the image below
  * Remove the comment(#) from lines 7, 8, 9, and 10 (Don't delete the entire line, just the comment)
  * Add a comment(#) in front of lines 14 and 15
  * Save and exit notepad
* Go back to the powershell window
```
Unblock-File .\windows-prep.ps1
Set-ExecutionPolicy RemoteSigned
Y
.\windows-prep.ps1
```
![image](https://user-images.githubusercontent.com/60114072/231482600-9b8d876f-b884-490f-a827-c6c1b7661995.png)

* You will be prompted to enter a new password for your deployer user, do so
* Reboot the box
* After rebooting, reopen the windows-prep.ps1 file (open powershell, notepad .\windows-prep.ps1)
* Copy line 13, and paste it in powershell and run the command, your machine will then power off

* Next we will remove the CD-ROM, and take a snapshot
  * Go back to the ESXi server page, right click on dc1, select edit settings
  * Change CD/DVD from Datastore ISO File to Host Device, click save


#### Win10 more sysprep
* In win10, open powershell, run as admin
```
wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/windows-prep.ps1 -Outfile windows-prep.ps1
notepad .\windows-prep.ps1
```
* Edit the file to match the image below
  * Remove the comment(#) from lines 7, 8, 9, and 10 (Don't delete the entire line, just the comment)
  * Add a comment(#) in front of lines 14 and 15
  * Save and exit notepad
* Go back to the powershell window
```
Unblock-File .\windows-prep.ps1
Set-ExecutionPolicy RemoteSigned
Y
.\windows-prep.ps1
```

* You will be prompted to enter a new password for your deployer user, do so
* Reboot the box
* After rebooting, reopen the windows-prep.ps1 file (open powershell, notepad .\windows-prep.ps1)
* Copy line 13, and paste it in powershell and run the command, your machine will then power off
 

* Next we will remove the CD-ROM, and take a snapshot
  * Go back to the ESXi server page, right click on dc1, select edit settings
  * Change CD/DVD from Datastore ISO File to Host Device, click save

### Take snapshots of win10 and server-core-2019-base, make sure vms are powered off, name them Base

## 9.1 Server Core Linked Clone
* Tasks
  * Use 480-utils to create a linked clone of your server 2019 core base, drop it on the BLUE-LAN and call it dc-blue1
  * Start dc-blue1
  * Create a function in 480-utils that can set a static ip of for windows systems using the Invoke-VMScript function.  This function, in addition to guest credentials, can call an operating system command like netsh.  Set the blue1-dc's static ip to 10.0.5.5, set the netmask, gateway and name server appropriately

<img width="1089" alt="Screen Shot 2023-04-18 at 10 14 09 PM" src="https://user-images.githubusercontent.com/60114072/232948919-ebae4252-9832-4fdb-8515-af27358134e1.png">

* Installing the domain controller resources
  * https://notesofascripter.com/2016/04/05/using-powercli-set-ip-update-vmware-tools/
  * https://mikewu.org/vmware/change-ip-join-vm-domain-powercli-vmware/
  * https://vdc-repo.vmware.com/vmwb-repository/dcr-public/6fb85470-f6ca-4341-858d-12ffd94d975e/4bee17f3-579b-474e-b51c-898e38cc0abb/doc/Invoke-VMScript.html

* Setting the IP Address resources
  * https://notesofascripter.com/2016/04/05/using-powercli-set-ip-update-vmware-tools/
  * https://learn.microsoft.com/en-us/powershell/module/nettcpip/set-netipaddress?view=windowsserver2022-ps
  * https://techgenix.com/configurestaticipwiththenetshcommand-lineutility/

# Ansible Playbook and Inventory File
* Playbook: https://github.com/Sarah-F/NET-SEC-SYS-480-DevSecOps/blob/main/ansible/milestone9/windows-playbook.yml
* Inventory File: https://github.com/Sarah-F/NET-SEC-SYS-480-DevSecOps/blob/main/ansible/milestone9/windows.yml
