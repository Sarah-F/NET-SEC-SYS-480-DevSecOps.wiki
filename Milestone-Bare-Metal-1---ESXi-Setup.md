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
  * DNS CONFIGUREATION
![image](https://user-images.githubusercontent.com/60114072/213225985-90e14113-b054-4d79-b50c-ed4babeccaaa.png)
  * DNS SUFFIXES
![image](https://user-images.githubusercontent.com/60114072/213226317-67d205a2-75ba-41f9-974c-cfc0f73c53b2.png)
* Make sure to exit the wizard until you get back to the system customization page
* In chrome, go to 192.168.7.31 (your static IP)

UEFI disk 2

