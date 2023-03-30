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

* Revert wazuh, xubuntu-1 and xubuntu-2 to base snapshots.

### Not: Make sure your netplan nameservers look like the image below, add 8.8.8.8, remember to do a sudo netplan apply
![image](https://user-images.githubusercontent.com/60114072/228596244-9866463e-02b8-489d-8feb-162638c8f045.png)


## Use Ansible to install the SIEM of your choice on the BLUE1-LAN.
* Your ansible script should install the software and add an account for which to administer the service

### Inventory File
* On xubuntu-wan, in visual studio code, create a wazuh folder, then create an inventory file called wazuh.yml

![image](https://user-images.githubusercontent.com/60114072/228584742-23807cdd-022e-4d12-b652-3473078d9b1e.png)

### Playbook
* Then create the wazuh playbook. 
* First download the script to install the wazuh server via ansible and copy the script to the wazuh-vm
  * In the visual studio terminal enter the following command, a wazuh-install.sh file should be created in your visual studio code environment
```
curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh
```

![image](https://user-images.githubusercontent.com/60114072/228585787-ae080ea9-813c-4270-b196-a403fbaf05e9.png)

* Create a task to create the wazuh server

![image](https://user-images.githubusercontent.com/60114072/228585139-909afb6c-e1b6-4cd8-9b82-ada91f95ad5d.png)

* Run the playbook

![image](https://user-images.githubusercontent.com/60114072/228586508-938d4b57-6252-41ee-9a14-6b418a20fd43.png)

* Figure out how to install the server via ansible, and how to pull and untar the tar file
* Go to chrome, open up a your wazuh agent ```https://10.0.5.29```

<img width="1248" alt="Screen Shot 2023-03-25 at 11 51 43 PM" src="https://user-images.githubusercontent.com/60114072/227754322-53cac7f3-d293-4a48-860f-fa4e24031691.png">

```
##### Create a wazuh group

* Find the groups screen in Wazuh, create a new group called linux
```

##### Create a wazuh agent
* Download the script to install the wazuh agent via ansible and copy the script to the ubuntu-1 vm
  * In the visual studio terminal enter the following command, a wazuh-install.sh file should be created in your visual studio code environment
```
curl -so wazuh-agent-4.3.10.deb https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.3.10-1_amd64.deb
```


* On ubuntu-1 and ubunut-2 (via ssh from xubuntu-wan)
```
ssh rangeuser@10.0.5.30 
ssh rangeuser@10.0.5.31
```
```
sudo -i
curl -so wazuh-agent-4.3.10.deb https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.3.10-1_amd64.deb
ls
sudo WAZUH_MANAGER='10.0.5.29' WAZUH_AGENT_GROUP='default' dpkg -i ./wazuh-agent-4.3.10.deb
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
sudo systemctl status wazuh-agent
```

![image](https://user-images.githubusercontent.com/60114072/227811187-414421e3-d9c6-4b6e-8b68-c77c36584487.png)
![image](https://user-images.githubusercontent.com/60114072/227811250-4f9b4d90-b1f3-4787-86d2-b0ee7e1c307e.png)

##### Attempt an ssh login using an invalid user on your wazuh vm (sshed from xubuntu-wan).  Search wazuh's wazuh security events until you find the associated event.


