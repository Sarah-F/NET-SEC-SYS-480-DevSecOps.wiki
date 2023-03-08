# Milestone 7- Deploying and Post Provisioning of BlueX Linux Servers

## 7.1 Create a Rocky 9.1 Base VM
* Download Rocky iso
* Open cmd prompt and ssh into ESXi server, then cd into the isos folder
```
ssh root@192.168.7.31
cd vmfs/volumes/datastore1-super21/isos
```
* Open a new chrome page and go to 192.168.3.120:8000, copy to link to the rocky iso
```
wget http://192.168.3.120:8000/Rocky-9.1-x86_64-minimal.iso
```