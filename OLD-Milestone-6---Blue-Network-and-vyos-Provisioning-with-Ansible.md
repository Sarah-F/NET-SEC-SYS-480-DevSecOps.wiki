# Milestone 6 - Blue Network and vyos Provisioning with Ansible
* https://developer.vmware.com/docs/powercli/latest/products/vmwarevsphereandvsan/categories/powercli/

## Creating a Virtual Switch and PortGroup
* https://vmiss.net/continuing-to-get-set-with-powercli-and-standard-vswitches/
* https://vdc-download.vmware.com/vmwb-repository/dcr-public/73d6de02-05fd-47cb-8f73-99d1b33aea17/850c6b63-eb82-4d9c-bfcf-79279b5e5637/doc/New-VirtualSwitch.html
* https://www.vmadmin.co.uk/resources/48-vspherepowercli/403-using-powercli-to-get-the-ip-address-of-a-vm
* On xubuntu-wan, in visual code studio, in 480-utils.psm1, enter the following code in the editor
```
function Create_vSwitch([string] $vSwitchName, [string] $portGroupName){
    try{
        Write-Host $vSwitchName
        Write-Host $portGroupName

        New-VirtualSwitch -VMHost '192.168.7.31' -Name $vSwitchName
        Get-VMHost '192.168.7.31' | Get-VirtualSwitch -name $vSwitchName | New-VirtualPortGroup -Name $portGroupName
    }
    catch{
        Write-Host "Error with virtual switch and port group creation."
        exit
    }
}
```

## Use your cloning feature to create a new linked clone of your vyos base image called blue1-fw
* in the 480 driver
```
#Milestone6-Blue1
Write-Host "Create a new virtual switch and port group"
$vSwitchName = Read-Host -Prompt "Enter the name of the virtual switch you wish to create"
$portGroupName = Read-Host -Prompt "Enter the name of the port group you wish to create"
Create_vSwitch -vSwitchName $vSwitchName -portGroupName $portGroupName
Get-VirtualSwitch
#Get-IP -vmName '480-fw' -vcenter_server 'vcenter.sarah.local'
#New-Network -networkName 'BLUE1-LAN' -esxi_host_name '192.168.7.31' -vcenter_server 'venter.sarah.local'
```


## Create a utility function within 480-utils.ps1 that will start a VM or VMs with by name. 
* in the 480-utils.psm1

```
function VMStatus([string] $vmToCheck){
    Get-VM -Name $vmToCheck
}
function VMStart([string] $vmToStart){
    try{
        Get-VM -Name $vmToStart
        Start-VM -VM $vmToStart -Confirm
    }
    catch {
        Write-Host "Your VM is already on"
    }
}

function VMStop([string] $vmToStop){
    try{
        Get-VM -Name $vmToStop
        Stop-VM -VM $vmToStop -Confirm
    }
    catch {
        Write-Host "Your VM is already off"
    }
}
```
* in the 480-driver
```
#Milestone6.2
# Create Start and Stop Function
$vmToCheck = Read-Host -Prompt "Enter the name of the virtual machine you would like to ccheck the status of"
VMStatus -vmToCheck $vmToCheck
$vmToStart = Read-Host -Prompt "Enter the name of the virtual machine you would like to start"
VMStart -vmToStart $vmToStart
Get-VM
$vmToStop = Read-Host -Prompt "Enter the name of the virtual machine you would like to stop"
VMStop -vmToStop $vmToStop
Get-VM
```

## Create a utility function called Set-Network within 480-utils.ps1 that sets a virtual machine network adapter to the network of your choice.  In your video, [demo](https://drive.google.com/file/d/1dlwClr738ZuB6vjhM4__ifof-lzh9bBg/view?usp=share_link)nstrate this against the internal eth1 interface on fw-blue1.  Here's a demo that covers Deliverables 2,3, and 4.

## Image of fw-blue1 vm configurations

<img width="1335" alt="Screen Shot 2023-03-06 at 10 50 03 PM" src="https://user-images.githubusercontent.com/60114072/223316130-cff5d4d6-5d8c-4a36-ab0a-36854e33dbc1.png">


## 6.3 Ansible Ping

###### Note, I did steps out of order, the correct order is
* First you are supposed to run the Get-IP command on fw-blue1
* The you create fw-blue1-vars.txt
* Next go to your 480-fw do a show configuration and copy the configuration and paste it into config.boot.j2 to make the config file outline
* You are not supposed to manually configure fw-blue1

* In Milestone 4 VCenter AD Integration, PowerCLI and Linked Clones, we installed the ansible dependancies. 
* https://greenmountaincyber.com/docs/topics/vmware/powercli/xubuntu-dependencies
* The next step is to open chrome and go to the vmware within xubuntu-wan: http://vcenter.sarah.local and open the newly created fw-blue1, enter the following configurations into your new machine
```
configure
set system host-name fw-blue1

show interfaces
delete interfaces ethernet eth0 address dhcp
set interfaces ethernet eth0 address 10.0.17.200/24
set interfaces ethernet eth1 address 10.0.5.2/24
set interfaces ethernet eth0 description 480-WAN
set interfaces ethernet eth1 description BLUE1-LAN

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2

set system name-server 192.168.17.4

set service dns forwarding listen-address 10.0.5.2
set service dns forwarding allow-from 10.0.5.0/24
set service dns forwarding system

set nat source rule 10 source address 10.0.5.0/24
set nat source rule 10 outbound-interface eth0
set nat source rule 10 translation address masquerade

commit
save

show
```

* Go back to visual code studio 
* Create a new folder in vscode called ansible, and within ansible, create a folder called inventories, within inventories create a file called fw-blue1-vars.txt
* Open the new file you created and in the editor enter the following.
```
[vyos]
10.0.17.102 hostname=fw-blue1 mac=00:50:56:bd:31:ba wan_ip=10.0.17.200 lan_ip=10.0.5.2 lan=10.0.5.0/24 name_server=10.0.17.4 gateway=10.0.17.2

[vyos:vars]
ansible_python_interpreter=/usr/bin/python3
```
* Save the file

* in the vscode terminal enter the following to conduct the ansible ping
```
cd ansible
ansible vyos -m ping -i inventories/fw-blu1-vars.txt --user vyos --ask-pass
```




