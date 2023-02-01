# Milestone Bare Metal 1 - ESXi Setup
## esxi networking info:
* Server number = 21
* IPMI DHCP = 192.168.7.53
* Esxi = 192.168.7.31
* Static IP = 192.168.7.31
* Subnet mask = 255.255.255.255
* Gateway = 192.168.7.250
* DNS 192.168.4.5, 192.168.4.5
* hostname = super21
* dns suffix = cyber.local
* https://docs.google.com/spreadsheets/d/12AtQA0BSkbu2t7zwyTk9PmxbdpZ7wXWYE0rvLDQ_8SY/edit#gid=0

## Requirements
* The rough steps you will take, document and test include.
  * Access the server console iKVM (note, in previous classes we used IPMI, however we are constrained for IP addresses).
  * Boot to an ESXi8 Installer USB Stick
  * Install ESXi 8
  * Configure the Management Network
  * Access the ESXi web interface
  * Remove the IPMI interface connection
  * Configure any secondary datastores available
  * Create a virtual 480-WAN
  * Deploy your cyber.local gateway system called 480-fw
  * Deploy a 480-WAN based virtual machine (xubuntu-wan)

* To log into server, type 192.168.7.53 into chrome
![image](https://user-images.githubusercontent.com/60114072/213211931-40336a79-af84-4e36-8934-08263bbf91a1.png)
* Plug in usb into server
* To get to user interface, click remote control, select IKVM
![image](https://user-images.githubusercontent.com/60114072/213216522-7c0af971-4cec-4ab6-820d-ea9505d0ba6a.png)
* Go through boot up menu, When you reach this page select ATA
![image](https://user-images.githubusercontent.com/60114072/213218882-1cbfa72a-095d-4a9f-853f-6f66109a7e13.png)
* Create a password and go through the set up wizard, go with defaults
* After finishing the wizard, log into your server, you will see this page:
![image](https://user-images.githubusercontent.com/60114072/213222920-eeda2563-67ba-4459-be31-3797deb7894f.png)
* Select Configure Management Network
  * NETWORK ADAPTER: Plug in IPMI interface and production interface, Select Network Adapters
![image](https://user-images.githubusercontent.com/60114072/213229113-9d745a77-0cea-4411-ab53-ba41bba6ea65.png)
  * IPV4 CONFIGURATION:

![image](https://user-images.githubusercontent.com/60114072/213225573-e458fe05-1bef-46de-a959-968eee5dc01c.png)
  * DNS CONFIGUREATION:

![image](https://user-images.githubusercontent.com/60114072/213225985-90e14113-b054-4d79-b50c-ed4babeccaaa.png)
  * DNS SUFFIXES:

![image](https://user-images.githubusercontent.com/60114072/213226317-67d205a2-75ba-41f9-974c-cfc0f73c53b2.png)
* Make sure to exit the wizard until you get back to the system customization page
* In chrome, go to 192.168.7.31 (your static IP)

## Configuring Data Stores, Enabling SSH
* https://drive.google.com/file/d/1bh5nMNTw9JsaQ5B7mDR-tQSGX2HTuvHn/view
* In chrome, in the 192.168.7.31 page (your static IP)
<img width="1209" alt="Screen Shot 2023-01-20 at 11 59 21 AM" src="https://user-images.githubusercontent.com/60114072/213758274-d69901f2-85d1-4727-b069-eb561b96307b.png">
* Click storage, right click datastore1 and select rename, make new name datastore1-super21

* <img width="422" alt="Screen Shot 2023-01-20 at 12 02 09 PM" src="https://user-images.githubusercontent.com/60114072/213759390-ee57f255-3174-453d-a2a0-90dff6ac9eca.png">

* SKIP ADDING SECOND DATASTORE IF USING NEW SERVERS
* Click on datastore1-super21
<img width="1212" alt="Screen Shot 2023-01-20 at 12 09 51 PM" src="https://user-images.githubusercontent.com/60114072/213761166-48e4a609-7190-4413-88f2-8a57a4560574.png">
* Select datastore browser, click create directory, name. the new directory isos
<img width="985" alt="Screen Shot 2023-01-20 at 12 29 16 PM" src="https://user-images.githubusercontent.com/60114072/213764895-122b88c9-2c1c-4137-9026-f202c16438c9.png">
<img width="971" alt="Screen Shot 2023-01-20 at 12 30 03 PM" src="https://user-images.githubusercontent.com/60114072/213765070-00360d3c-d370-469c-b4bb-53828b972275.png">
* Next, select host (on the menu on the left hand side), then click actions, click services, click enable secure shell (SSH)
<img width="1217" alt="Screen Shot 2023-01-20 at 12 33 21 PM" src="https://user-images.githubusercontent.com/60114072/213765637-0384ebd2-dc11-4726-a8e2-aeb8f674482b.png">

## Downloading isos to ESXi
* Open cmd prompt and ssh into ESXi serve, then cd into the isos folder you made
```
ssh root@192.168.7.31
cd vmfs/volumes/datastore1-super21/isos
```
![image](https://user-images.githubusercontent.com/60114072/214592886-8c8973d1-445f-461e-b8d1-30c21fd23933.png)

* Open a new chrome page and go to ```192.168.3.120:8000```, and wget vyos1.4 and xubuntu isos
```
wget http://192.168.3.120:8000/vyos-1.4-rolling-202301111512-amd64.iso
wget http://192.168.3.120:8000/xubuntu-22.04.1-desktop-amd64.iso
wget http://192.168.3.120:8000/VMware-VCSA-all-8.0.0-20519528.iso
```
![image](https://user-images.githubusercontent.com/60114072/214594514-a8be632d-61aa-4333-a877-e6904cf91bb6.png)

* In the EXSi, click on Networking on the lefthand menu, then select virtual switches within the networking page
<img width="1207" alt="Screen Shot 2023-01-22 at 8 01 41 PM" src="https://user-images.githubusercontent.com/60114072/213950493-1aec3f15-aff6-4a40-a32b-51562769e10d.png">

* Click add standard virtual switch, name it 480-WAN and remove the uplink, click add (ignore the red in the image)
<img width="800" alt="Screen Shot 2023-01-22 at 8 05 20 PM" src="https://user-images.githubusercontent.com/60114072/213950725-f57aae2e-5f15-4942-b9be-69d83a294eec.png">

* The next step is to add port groups
* In the Networking section, click port groups
<img width="1196" alt="Screen Shot 2023-01-22 at 8 08 40 PM" src="https://user-images.githubusercontent.com/60114072/213950912-13cd18c6-22e6-49d3-84f4-83be73bb5149.png">

* Click add port group: Name: 480-WAN-PortGroup; Switch: 480-WAN, click add (Ignore the red in the image)
<img width="480" alt="Screen Shot 2023-01-22 at 8 12 17 PM" src="https://user-images.githubusercontent.com/60114072/213951110-8f9905bb-56c1-4400-8830-6f9d0990ba79.png">

## Creating a vyos firewall
* Click on Storage on the navigator menu, click on datastore1
![image](https://user-images.githubusercontent.com/60114072/214590101-52131c7d-a097-4061-b07d-8e252af75471.png)

* Click datastore browser, select datastore1-super21, click isos, look for the vyos1.4 iso, then click close
![image](https://user-images.githubusercontent.com/60114072/214596820-3ba7e7a6-c6e9-4f93-b8d8-79901306fd35.png)

* Click on virtual machines on the navigator menu
![image](https://user-images.githubusercontent.com/60114072/214597109-3a200d15-2e65-4755-94be-7088b7f15644.png)

* Click Create / Register VM, make sure the configuration matches the images below
* 1. Select creation type
![image](https://user-images.githubusercontent.com/60114072/214597272-0ac3de14-b435-46e9-9327-3fcaadf55ede.png)

* 2. Select a name and guest OS
![image](https://user-images.githubusercontent.com/60114072/214597576-45c9a7e4-5c83-4d03-8d1d-94bdecea6759.png)

* 3. Select storage
![image](https://user-images.githubusercontent.com/60114072/214597633-2c7f54ac-b35c-4203-a61f-886ec715810d.png)

* 4 Customize settings
  * Memory: 1024 MB
  * Hard disk: 8 GB
    * Disk provisioning: Thin provisioned
  * Network Adapter 1: VM Netowrk
(Scroll to top, click add network adapter)
  * New Network Adapter: VM Netowrk
  * CD/DVD Drive: Datastore ISO file
    * You will be brought back to the isos file, select datastore1-super21, click isos, look for the vyos1.4 iso, then click select
![image](https://user-images.githubusercontent.com/60114072/214601167-b2e3334d-ee19-4974-aecd-60c88b77e135.png)

![img1](https://user-images.githubusercontent.com/60114072/214601279-587be147-89dd-4a73-a1b4-ce673972776e.PNG)
![img2](https://user-images.githubusercontent.com/60114072/214601277-3f4ce4bd-1bd9-4c20-9836-64e115313457.PNG)
  * Click next, then finish

* Click on the new firewall you just made
![image](https://user-images.githubusercontent.com/60114072/214604154-8ed8c03d-50bf-431c-b375-31ccbb39c242.png)
* Click power on, then click console and select open console in a new tab, log in:
```
install image
```
* The screenshots below show the configuration
![image](https://user-images.githubusercontent.com/60114072/214606160-0402126e-a6c7-4790-86fb-7774c900d758.png)
![image](https://user-images.githubusercontent.com/60114072/214606760-ed914df9-e285-41ec-960f-0b6f5ae429dc.png)
![image](https://user-images.githubusercontent.com/60114072/214607546-439b1859-227b-40ca-a0de-0e209c0a3118.png)

* Re-log in and configure the firewall
```
configure
show interfaces
delete interfaces ethernet eth0 hw-id
delete interfaces ethernet eth1 hw-id
commit
save
show interfaces
set interfaces ethernet eth0 address dhcp
set service ssh listen-addesss 0.0.0.0
commit
save
exit
poweroff,y
```
* Exit console tab
* show interfaces and show service
![image](https://user-images.githubusercontent.com/60114072/214609517-30017cc8-b390-416a-9be1-cb5bc646ef4e.png)

* Next we need to remove the CD-ROM in order to clone the base vm
* Go back to the ESXi page, In the 480-fw firewall, click edit-settings, go to the CD/DVD Drive tab and change it from Datastore ISO file to Host device, and make sure that there is no check mark in the connect box, click save
![image](https://user-images.githubusercontent.com/60114072/214611208-263c0c80-53cf-483c-a961-28d6beb71a67.png)
* Right click on 480-fw on the navigator menu, select snapshots, then select take snapshot, name the snapshot Base-vyos-fw
![image](https://user-images.githubusercontent.com/60114072/214611720-a843b0f5-b560-4397-9771-d6fbcbede08e.png)
![image](https://user-images.githubusercontent.com/60114072/214612119-957b9325-3c6a-4b79-8741-c9870890ba27.png)
* In the 480-fw firewall, click edit-settings, go network adapter 2 to 480-WAN-PortGroup, click save
![image](https://user-images.githubusercontent.com/60114072/214613225-5475bb9b-dd7f-4c43-b575-93a08c0df4b9.png)
* Click 480-fw, click power on, then click console and select open console in a new tab, log in
* Type ```show interfaces to see if you now have an IP address
![image](https://user-images.githubusercontent.com/60114072/214616490-ae0da231-de24-4b7a-b4b9-14374b36a8d8.png)
* open a command prompt on the desktop and ssh into the eth0 address (that way you can copy and paste configs)
```
ssh vyos@192.168.7.174
configure
set system login user vyos authentication plaintext-password [password}
commit
save
show interfaces
delete interfaces ethernet eth0 address dhcp
set interfaces ethernet eth0 address 192.168.7.61/24
commit
save
~ You will be kicked out of the ssh session, create a new one with the new address 
ssh vyos@192.168.7.61
ping 192.168.7.250
configure
set protocols static route 0.0.0.0/0 next-hop 192.168.7.250
set interfaces ethernet eth0 description CYBERLAB
set interfaces ethernet eth1 description 480-WAN
set interfaces ethernet eth1 address 10.0.17.2/24
set system name-server 192.168.4.4
set system name-server 192.168.4.5
set system host-name 480-fw
set service dns forwarding listen-address 10.0.17.2
set service dns forwarding allow-from 10.0.17.0/24
set service dns forwarding system
set nat source rule 10 source address 10.0.17.0/24
set nat source rule 10 outbound-interface eth0
set nat source rule 10 translation address masquerade
commit
save
ping google.com
show interfaces
```
![image](https://user-images.githubusercontent.com/60114072/214623080-1cc2f92c-0d39-4321-9c7e-a8c3e5345372.png)
![image](https://user-images.githubusercontent.com/60114072/214624725-ae499b26-d740-493c-ac8d-964d3db13680.png)

## Creating an xubuntu-wan
https://drive.google.com/file/d/1ROPsYpkJQ1UdHI7_QthZ179287Xf-UBS/view 
* Click virtual machines on the navigator menu
* Click Create / Register VM, make sure the configuration matches the images below

* 1. Select creation type
![image](https://user-images.githubusercontent.com/60114072/214597272-0ac3de14-b435-46e9-9327-3fcaadf55ede.png)

* 2. Select a name and guest OS
<img width="941" alt="Screen Shot 2023-01-28 at 1 35 00 PM" src="https://user-images.githubusercontent.com/60114072/215284892-ac49fd12-9c6f-4c47-a5a8-a6efef25c2d5.png">

* 3. Select storage
<img width="940" alt="Screen Shot 2023-01-28 at 1 35 22 PM" src="https://user-images.githubusercontent.com/60114072/215284914-dd376d4c-a49f-4811-856a-a0183cdab2fc.png">

* 4 Customize settings
  * CPU: 2
  * Memory: 3 GB
  * Hard disk: 30 GB
    * Disk provisioning: Thin provisioned
  * Network Adapter 1: VM Netowrk
  * CD/DVD Drive: Datastore ISO file
    * You will be brought back to the isos file, select datastore1-super21, click isos, look for the xubuntu iso, then click select
<img width="720" alt="Screen Shot 2023-01-28 at 1 37 37 PM" src="https://user-images.githubusercontent.com/60114072/215285051-b0ac515b-bd29-4c44-9957-16fc54f30af6.png">

  * This is what your changes to customized settings should look like
<img width="938" alt="Screen Shot 2023-01-28 at 1 41 44 PM" src="https://user-images.githubusercontent.com/60114072/215285193-887f1385-736b-4608-9438-88ff784294bb.png">

<img width="937" alt="Screen Shot 2023-01-28 at 1 42 43 PM" src="https://user-images.githubusercontent.com/60114072/215285233-e33ab4c4-197c-4bf4-91c1-1dd4ff433eb6.png">
  * Click next, then finish

* You should now see the new virtual machine you made in your virtual machines page
<img width="1286" alt="Screen Shot 2023-01-28 at 1 43 15 PM" src="https://user-images.githubusercontent.com/60114072/215285252-af82e081-035f-403c-9c19-a15d3e2d1217.png">

* Click on the xubuntu-wan vm and click power on, then click console, and select open console in new tab
<img width="1293" alt="Screen Shot 2023-01-28 at 1 51 50 PM" src="https://user-images.githubusercontent.com/60114072/215285577-1bfa995c-2571-42d4-aedd-e4fedc127e90.png">

* Xubuntu set up wizard:
  * Click install xubuntu
<img width="655" alt="Screen Shot 2023-01-28 at 1 54 46 PM" src="https://user-images.githubusercontent.com/60114072/215285752-d15a6eb4-2bed-4b48-98fb-9bb6a0bf9922.png">

  * Go wiht defaults (english), click continue
<img width="644" alt="Screen Shot 2023-01-28 at 1 55 51 PM" src="https://user-images.githubusercontent.com/60114072/215285800-856bbad9-0bd9-4ec6-b8a3-5fcc48a04eb8.png">

  * Select minimal install, click continue
<img width="647" alt="Screen Shot 2023-01-28 at 1 56 29 PM" src="https://user-images.githubusercontent.com/60114072/215285837-e989ad66-60f7-40f9-85b3-52321957aeb1.png">

  * Go with defauly, click install now
<img width="621" alt="Screen Shot 2023-01-28 at 1 58 17 PM" src="https://user-images.githubusercontent.com/60114072/215285940-eff22b96-ed2b-49b5-8a2c-cab2f2aa27e1.png">

  * Click continue
<img width="618" alt="Screen Shot 2023-01-28 at 1 59 09 PM" src="https://user-images.githubusercontent.com/60114072/215285992-66a27a86-917f-40bf-b861-9a2c8da94d7b.png">


  * Click continue
<img width="610" alt="Screen Shot 2023-01-28 at 1 59 35 PM" src="https://user-images.githubusercontent.com/60114072/215286011-f2d47c95-7466-4d4f-b3c2-1d0823480d3b.png">

  * Create credentials, click continue
<img width="619" alt="Screen Shot 2023-01-28 at 2 03 40 PM" src="https://user-images.githubusercontent.com/60114072/215286181-0958c986-4112-41fb-957d-18c0bb3bfd6c.png">

  * Once the installation is complete, click restart now
<img width="376" alt="Screen Shot 2023-01-28 at 2 10 44 PM" src="https://user-images.githubusercontent.com/60114072/215286538-7b06b989-2167-4c19-b346-55e0cd579508.png">

### Log into your ubuntu machine and run the script linked below to prepare ubuntu desktop vm for linked cloning, to run the script follow the steps below
https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-desktop.sh
  * Open terminal emulator
```
sudo -i
wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-desktop.sh
```
<img width="605" alt="Screen Shot 2023-01-28 at 2 40 23 PM" src="https://user-images.githubusercontent.com/60114072/215287593-f7fed0f8-da39-463d-85be-5948e564e7de.png">

```
ls
cat ubuntu-desktop.sh
chmod +x ubuntu-desktop.sh
./ubuntu-desktop.sh
ls
```

<img width="487" alt="Screen Shot 2023-01-28 at 2 48 51 PM" src="https://user-images.githubusercontent.com/60114072/215287871-e842be37-8bbb-497d-9252-21f76745dcf7.png">

* Remove everything except snap
```
rm chrome-remote-desktop_current_amd64.deb
rm ubuntu-desktop.sh
ls
shutdown
```
<img width="591" alt="Screen Shot 2023-01-28 at 2 55 27 PM" src="https://user-images.githubusercontent.com/60114072/215288130-958444c1-6cd4-4c9f-b54b-5b124443729e.png">

* Return to the ESXi server page, right click on xubuntu-wan, select edit settings, go to the CD/DVD Drive tab and change it from Datastore ISO file to Host device, and make sure that there is no check mark in the connect box, click save

<img width="1214" alt="Screen Shot 2023-01-28 at 3 21 59 PM" src="https://user-images.githubusercontent.com/60114072/215289162-a79fcf2c-e412-40c2-99a6-092b62ca615b.png">

* Right click on xubuntu-wan on the navigator menu, select snapshots, then select take snapshot, name the snapshot Base-xubuntu-wan
<img width="482" alt="Screen Shot 2023-01-28 at 3 24 15 PM" src="https://user-images.githubusercontent.com/60114072/215289254-d561ae57-2f9b-4568-860b-50a1960f24e3.png">

* In xubuntu-wan, click edit-settings, go network adapter 1, change it to 480-WAN-PortGroup, click save
<img width="799" alt="Screen Shot 2023-01-28 at 3 26 29 PM" src="https://user-images.githubusercontent.com/60114072/215289329-5dc470b2-d275-43a3-8c82-17881eabfd32.png">

* Click xubuntu-wan, click power on, then click console and select open console in a new tab, log in

### Creating sudo user and deleting old user
* Open a terminal emulator window in xubuntu-wan
* To create the new user:
```
sudo -i
adduser user3
usermod -aG sudo user3
chsh -s /bin/bash user3
```
<img width="400" alt="Screen Shot 2023-01-29 at 10 04 16 PM" src="https://user-images.githubusercontent.com/60114072/215378799-375f9f8b-1752-44b5-8e36-7f5d05be9365.png">


* To delete the old user
* Log into the new user you created, then open a new terminal emulator window
```
userdel -r champuser
```
<img width="466" alt="Screen Shot 2023-01-29 at 10 09 08 PM" src="https://user-images.githubusercontent.com/60114072/215379320-f8858eb0-6793-4f96-876c-318bf0aab9a8.png">

<img width="412" alt="Screen Shot 2023-01-29 at 10 10 14 PM" src="https://user-images.githubusercontent.com/60114072/215379439-27fadb24-2edd-48bb-8941-fdae100eb0f7.png">

```
id
ls /home
```
<img width="437" alt="Screen Shot 2023-01-29 at 10 13 31 PM" src="https://user-images.githubusercontent.com/60114072/215379767-cc1680d5-1597-45fb-9719-2dc45c8922bb.png">

### To add a static ip
* Click on the spinning icon in the top right-hand corner, click edit settings, select edit Wired connection 1, select IPv4 settings, click add, configure the following setting, make sure to change method from automatic to manual

<img width="593" alt="Screen Shot 2023-01-30 at 9 06 31 PM" src="https://user-images.githubusercontent.com/60114072/215641789-0900709b-51c4-4135-b0c3-e8de6b97df27.png">

* Click save and open terminal emulator

```
ip a
```
* To set a hostname
```
sudo hostnamesctl set-hostname xubuntu-wan
```

### Demo video commands (on xubuntu-wan)
```
hostname
ip a
```
* Open chrome, navigate to champlain.edu
* go back to the terminal
```
tracepath -bm 4 champlain.edu
```