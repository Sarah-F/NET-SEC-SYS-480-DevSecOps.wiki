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


