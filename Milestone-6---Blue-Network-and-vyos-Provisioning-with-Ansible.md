# Milestone 6 - Blue Network and vyos Provisioning with Ansible
* https://developer.vmware.com/docs/powercli/latest/products/vmwarevsphereandvsan/categories/powercli/

# Creating a Virtual Switch and PortGroup
* https://vmiss.net/continuing-to-get-set-with-powercli-and-standard-vswitches/
* https://vdc-download.vmware.com/vmwb-repository/dcr-public/73d6de02-05fd-47cb-8f73-99d1b33aea17/850c6b63-eb82-4d9c-bfcf-79279b5e5637/doc/New-VirtualSwitch.html
* On xubuntu-wan, in visual code studio, in 480-utils.psm1, enter the following code in the editor
```
function vSwitch(){
    try{
        New-VirtualSwitch -VMHost 'vcenter.sarah.local' -Name 'BLUE1-LAN-SWITCH'
        Get-VMHost 'vcenter.sarah.local' | Get-VirtualSwitch -name 'BLUE1-LAN-SWITCH'| New-VirtualPortGroup -Name 'BLUE1-LAN-PORTGROUP'
    }
    catch{
        Write-Host "Error with virtual switch and port group creation."
        exit
    }
```


in the 480 driver
```
Get-IP -vmName '480-fw' -vcenter_server 'vcenter.sarah.local'
New-Network -networkName 'BLUE1-LAN' -esxi_host_name '192.168.7.31 -vcenter_server 'vcenter.sarah.local'