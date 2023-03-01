# Milestone 6 - Blue Network and vyos Provisioning with Ansible
* https://developer.vmware.com/docs/powercli/latest/products/vmwarevsphereandvsan/categories/powercli/

# Creating a Virtual Switch and PortGroup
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


in the 480 driver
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




