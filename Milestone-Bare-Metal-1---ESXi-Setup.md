# Milestone Bare Metal 1 - ESXi Setup
## esxi networking info:
* Server number = 21
* IPMI DHCP = 192.168.7.53
* Esxi = 192.168.7.31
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
* Plug in usb
* To get to user interface, click remote control, select IKVM
![image](https://user-images.githubusercontent.com/60114072/213212398-f6641666-0422-4c24-8f3d-ffdce121e106.png)




UEFI disk 2

