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
* Create an wazuh ubuntu clone, make sure to update the ubuntu.yaml file to get everything set up properly. On wazuh, ubuntu-1, and ubuntu-2, In the netplan add 8.8.8.8 as a nameserver
* On wazuh
```
sudo -i
curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh
sudo bash ./wazuh-install.sh -a
```
* Save your credentials
* Go to chrome, open up a your wazuh agent ```https://10.0.5.29```
<img width="1248" alt="Screen Shot 2023-03-25 at 11 51 43 PM" src="https://user-images.githubusercontent.com/60114072/227754322-53cac7f3-d293-4a48-860f-fa4e24031691.png">

##### Create a wazuh agent
* Find the groups screen in Wazuh, create a new group called linux
* click on the wazuh logo, select management, select groups
* Click add a new group, name it linux
* click on the wazuh logo, select agents
  1. Operating System: Debian / ubuntu
  2. Architecture: x86_64
  3. Wazuh server address: 10.0.5.29
  4. assign the agent to a group: Linux

* On ubuntu-1 and ubunut-2 (via ssh from xubuntu-wan)
```
ssh rangeuser@10.0.5.30 
ssh rangeuser@10.0.5.31
```
```
sudo -i
curl -so wazuh-agent-4.3.10.deb https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.3.10-1_amd64.deb
ls
sudo WAZUH_MANAGER='10.0.5.29' WAZUH_AGENT_GROUP='Linux' dpkg -i ./wazuh-agent-4.3.10.deb
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
sudo systemctl status wazuh-agent
```
![image](https://user-images.githubusercontent.com/60114072/227811187-414421e3-d9c6-4b6e-8b68-c77c36584487.png)
![image](https://user-images.githubusercontent.com/60114072/227811250-4f9b4d90-b1f3-4787-86d2-b0ee7e1c307e.png)

##### Attempt an ssh login using an invalid user on your wazuh vm (sshed from xubuntu-wan).  Search wazuh's wazuh security events until you find the associated event.

# STUFF I CAN ANSIBILIZE:
* Installer: cat th wazuh-install file,  maybe ansibilize that
# agent creation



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



