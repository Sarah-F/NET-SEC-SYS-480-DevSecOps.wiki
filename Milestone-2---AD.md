# Milestone 2 - AD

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
