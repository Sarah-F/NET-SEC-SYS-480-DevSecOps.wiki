# Milestone 7- Deploying and Post Provisioning of BlueX Linux Servers

## 7.1 Create a Rocky 9.1 Base VM
### Download Rocky iso
* Open cmd prompt and ssh into ESXi server, then cd into the isos folder
```
ssh root@192.168.7.31
cd vmfs/volumes/datastore1-super21/isos
```
* Open a new chrome page and go to 192.168.3.120:8000, copy to link to the rocky iso
```
wget http://192.168.3.120:8000/Rocky-9.1-x86_64-minimal.iso
```

### Creating the Rocky VM
* Click on virtual machines on the navigator menu image
* Click Create / Register VM, make sure the configuration matches the images below
1.Select creation type image
  * Default settings
2.Select a name and guest OS image
![image](https://user-images.githubusercontent.com/60114072/223742389-d04b9a93-f5cf-4a0d-b01b-b5998726b86d.png)
3.Select storage image:
  * Default settings
4.Customize settings
  * Hard disk: open drop down
      * Disk provisioning: Thin provisioned
  * Network Adapter 1: 480-WAN
  * CD/DVD Drive: Datastore ISO file 
      * You will be brought back to the isos file, select datastore1-super21, click isos, look for the rocky, then click select
![image](https://user-images.githubusercontent.com/60114072/223743758-703eb42f-1f79-410c-8be3-3de0f2ca51e4.png)
![image](https://user-images.githubusercontent.com/60114072/223743817-951a9d38-0e71-4cc5-b625-16c1112d93ee.png)

### Starting up the rocky vm
* Go through the Rocky Linux Install Wizard
  * Language: Select english
  * Installation Menu:
![image](https://user-images.githubusercontent.com/60114072/223745434-e6c7479c-4005-4944-bf23-cab3a4670cb0.png)
![image](https://user-images.githubusercontent.com/60114072/223746683-cb1abcae-1a5a-4f0d-85e9-03c087db41dd.png)
![image](https://user-images.githubusercontent.com/60114072/223747309-fd46ef8d-36c7-4679-b0a6-cb3628551112.png)
![image](https://user-images.githubusercontent.com/60114072/223747643-7b07bc91-721e-4ef7-a6a6-6720521f29f7.png)

### Adding the script
```
sudo -i
wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh
ls
cat rhel-sealer.sh
./rhel-sealer.sh
```
* Take a snapshot of rocky turned off, call it Base

## 7.2 DHCP Services on fw-blue1 and a static (or dynamic) route on 480-fw
### Create a static route on 480-fw such that 480-WAN traffic destined to the BLUE network IP space (10.0.5.0/24) is routed to the fw-blue1's eth0 interface
* Open 480-fw
```
configure
show protocols
set protocols static route 10.0.5.0/24 next-hop 10.0.17.200
commit
save
```

### Using an ansible playbook, create the DHCP pool on fw-blue1
* Open xubuntu-wan, open visual studio code.
* Create the vyos-config.yml file and the fw-blue1-vars.yaml file
* Open fw-blue1
```
configure
show service
```
<img width="428" alt="Screen Shot 2023-03-09 at 12 12 39 AM" src="https://user-images.githubusercontent.com/60114072/223926610-b32a8368-b67c-464a-8456-7f40176530d2.png">

* Go back to vscode in xubuntu-wan, run the anisble playbook in the terminal
```
ansible-playbook -i inventories/fw-blue1-vars.yaml --ask-pass vyos-blue.yml
```
<img width="1061" alt="Screen Shot 2023-03-09 at 12 18 39 AM" src="https://user-images.githubusercontent.com/60114072/223927558-94021331-6e41-4c6e-8660-bad7e7e73ead.png">
<img width="961" alt="Screen Shot 2023-03-09 at 12 19 03 AM" src="https://user-images.githubusercontent.com/60114072/223927562-6397321c-9adb-4471-8449-14dedb2aab88.png">

* Go back to fw-blue1
```
configure
show service
```
<img width="691" alt="Screen Shot 2023-03-09 at 12 19 43 AM" src="https://user-images.githubusercontent.com/60114072/223927622-b551adaf-2f92-4fa9-b6c1-4cc43ebae5db.png">


### Using your version of 480-utils, create 3 rocky linked clones that land on the BLUE network, picking up a DHCP address.
* Note: I renamed all snapshots "Base"
* Note: I renamed the vm rocky-base, moved rocky-base to the BASEVM file
* Create a BLUE1 folder for your blue vms and move fw-blue there and later the rocky-1, rocky-2. and rocky-3 vms
* Created a new cloner, add the following to the bottom of 480-utils
![image](https://user-images.githubusercontent.com/60114072/223775143-728e04a7-63ab-4f06-aad8-dd6a1fd564eb.png)
![image](https://user-images.githubusercontent.com/60114072/223775338-c605ea1d-0582-4843-abfd-9a99b0dc451e.png)

* Run the 480 utils cloner function
<img width="815" alt="Screen Shot 2023-03-09 at 12 35 03 AM" src="https://user-images.githubusercontent.com/60114072/223929721-40ee42ab-3401-4b9f-bfc1-222e34328e86.png">

* do get-ip
<img width="596" alt="Screen Shot 2023-03-16 at 2 07 49 PM" src="https://user-images.githubusercontent.com/60114072/225712659-483a4709-7fb6-4c1c-881f-de4b5c1d6a63.png">
<img width="627" alt="Screen Shot 2023-03-20 at 9 18 03 AM" src="https://user-images.githubusercontent.com/60114072/226350437-ab15b241-6dae-4505-a6ca-040b750f0801.png">

# Milestone 7.3
* Create rocky-playbook.yml
https://github.com/Sarah-F/NET-SEC-SYS-480-DevSecOps/blob/main/ansible/rocky-playbook.yml

* Create linux.yaml
https://github.com/Sarah-F/NET-SEC-SYS-480-DevSecOps/blob/main/ansible/inventories/linux.yaml

* Create a public and private key pair on xubuntu-wan
  * https://phoenixnap.com/kb/generate-setup-ssh-key-ubuntu
  * Open up a terminal window in xubuntu-wan
```
mkdir –p $HOME/.ssh
chmod 0700 $HOME/.ssh
ssh-keygen
cat id_rsa.pub
```
  * use this public key in the linux.yaml file

Demo 7.3
* do get-ip
* Run ansinle playbook
* do get-ip again

<img width="609" alt="Screen Shot 2023-03-20 at 8 51 38 PM" src="https://user-images.githubusercontent.com/60114072/226495548-4a03ef53-98d3-49ef-b7d5-507b17cb9193.png">

# 7.4  Post Provisioning Ubuntu 1-2 with Ansible
* Repeat the 7.3 requirements with ubuntu.
* Deliverable 3.  Video demonstration showing successful ansible run for post provisioning of Ubuntu 1-2.  Walk through your playbook and inventory file for this part of the deliverable.  Use static IP addresses of 10.0.5.30 and 10.0.5.31 for Ubuntu 1 and 2 respectively.

* Run the 480 utils cloner function, make ubuntu-1 and ubuntu-2
<img width="1134" alt="Screen Shot 2023-03-20 at 10 16 16 PM" src="https://user-images.githubusercontent.com/60114072/226503782-eaa9aba9-bc97-458a-af96-4cd72ca7db95.png">
* Run the Get-IP function
<img width="602" alt="Screen Shot 2023-03-20 at 10 17 40 PM" src="https://user-images.githubusercontent.com/60114072/226503954-38f1d5d8-a0e1-4f40-ab2c-f879df991ac2.png">
<img width="635" alt="Screen Shot 2023-03-20 at 10 17 11 PM" src="https://user-images.githubusercontent.com/60114072/226503870-0244e999-4c05-420c-88e3-f87c40052b10.png">

* Create a netplan.j2 file
https://github.com/Sarah-F/NET-SEC-SYS-480-DevSecOps/blob/main/ansible/netplan.j2
<img width="417" alt="Screen Shot 2023-03-20 at 11 04 05 PM" src="https://user-images.githubusercontent.com/60114072/226508648-4703f798-7f5a-4750-83fd-6c91cef9b0c7.png">

* Create ubuntu-playbook.yml
https://github.com/Sarah-F/NET-SEC-SYS-480-DevSecOps/blob/main/ansible/ubuntu-playbook.yml

* Create ubuntu.yaml, Add an ubuntu child to ubuntu.yaml, change ansible_user
https://github.com/Sarah-F/NET-SEC-SYS-480-DevSecOps/blob/main/ansible/inventories/ubuntu.yaml

Demo 7.3
* do get-ip
<img width="634" alt="Screen Shot 2023-03-21 at 10 35 55 PM" src="https://user-images.githubusercontent.com/60114072/226787317-8d07e312-6d95-4db2-9751-c0b93cd74d19.png">

* Run ansible playbook
```
ansible-playbook -i inventories/linux.yaml --ask-pass ubuntu-playbook.yml -K
```

* do get-ip again
<img width="642" alt="Screen Shot 2023-03-21 at 10 43 18 PM" src="https://user-images.githubusercontent.com/60114072/226788364-3fb12578-114c-49ba-bc53-a54c586f6a23.png">

