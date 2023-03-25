# Milestone 8 - Putting the Sec in DevSecOps

## Use your 480-Utils Script to deploy the Linux Server of your choice, The example uses a rocky and ubuntu virtual machine from Milestone 7.
* I used the vms created in milestone7

## Add an Edit-Vm function to your 480-Utils that allows you to modify the memory and cpu count for a given VM.  SIEMs typically require more than the default
* https://virtuallythatguy.co.uk/increase-memory-of-a-vm-powercli/
* 480-utils
![image](https://user-images.githubusercontent.com/60114072/226926627-7b79cedf-afd3-46d4-bdb8-2988678e1fb2.png)

* 480driver
![image](https://user-images.githubusercontent.com/60114072/226926748-f4a0f4b4-5e56-4e73-b45b-351d171bfe1c.png)

* Successful Command Execution
![image](https://user-images.githubusercontent.com/60114072/226926972-7f47f60e-f9c7-4417-8985-67f1ceba23c1.png)

## Use Ansible to install the SIEM of your choice on the BLUE1-LAN.
* Your ansible script should install the software and add an account for which to administer the service

### Before going full steam ahead, try downloading and installing a wazuh agent and server before automating it.

#### Creating a wazuh server
* Power off xubuntu-lan, take a snapshot, 
```
curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```





### Install wazuh on xubuntu-lan
* https://documentation.wazuh.com/current/deployment-options/deploying-with-ansible/guide/install-ansible.html
  * Open a terminal page on xubuntu-wan
```
cd /etc/ansible/roles
sudo git clone --branch 4.3 https://github.com/wazuh/wazuh-ansible.git
ls
```
![image](https://user-images.githubusercontent.com/60114072/226930931-73ca67bd-2d86-4d5f-abdc-d128b0cff773.png)

### Install Wazuh indexer and dashboard
#### 1 - Accessing the wazuh-ansible directory
```
cd /etc/ansible/roles/wazuh-ansible/
ls
cd playbook
```



