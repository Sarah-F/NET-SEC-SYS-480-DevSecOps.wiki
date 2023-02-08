# Milestone 3 - vCenter

* NOTE FOR NEXT TIME: I set up vsphere with an IP rather than the hostname, this could create future problems if we need to change the IP address., next time make vsphere accessible via https://vcenter.sarah.local

* To Change the hostname
* go to https://10.0.17.3:5480
* Go to networking
![image](https://user-images.githubusercontent.com/60114072/217573565-058c113c-5256-4bba-9cfd-111abc800a40.png)
* Click edit network settings
![image](https://user-images.githubusercontent.com/60114072/217574136-98dbfafb-b594-44f9-bd43-369f11816094.png)
* Proof hostname changed:
![image](https://user-images.githubusercontent.com/60114072/217577816-f65152dc-63b7-47ad-ab93-d4e13e06dbac.png)

## Installing vcenter on xubuntu-wan
* Goto the ESXi server page, right click on xubuntu-wan, select edit settings, go to the CD/DVD Drive tab and select Datastore ISO file to Host device, and put it on the vCenter iso, make sure to click the connect check box
<img width="719" alt="Screen Shot 2023-02-05 at 2 00 44 PM" src="https://user-images.githubusercontent.com/60114072/216839314-8070cc00-6ce9-4987-b301-186b168d816b.png">
<img width="760" alt="Screen Shot 2023-02-05 at 2 02 11 PM" src="https://user-images.githubusercontent.com/60114072/216839370-68d280a1-db60-406a-ab54-d2f494f6b4d2.png">

* Open xubuntu-wan in new page, check if vCenter is mounted, if not click the home file, and right click on vcenter and click mount
<img width="631" alt="Screen Shot 2023-02-05 at 2 06 49 PM" src="https://user-images.githubusercontent.com/60114072/216839578-a15f7cc2-1485-401c-9c9d-f4ae1da5168f.png">

* Open terminal
```
cd /media/user3/VMWare VCSA/vcsa-ui-installer/lin64
./installer
```
* Stage 1 VMWare Install Wizard
  * Click install
<img width="1000" alt="Screen Shot 2023-02-05 at 2 11 54 PM" src="https://user-images.githubusercontent.com/60114072/216839847-b878eeb3-9db3-439e-8060-4ac8d77b6fe2.png">
  * 1.Introduction
    * Click next
<img width="1028" alt="Screen Shot 2023-02-05 at 2 16 52 PM" src="https://user-images.githubusercontent.com/60114072/216840067-55df40f2-b1c4-4b86-911f-677c348aed80.png">

  * 2.End user license agreement
    * Accept terms and conditions, Click next
<img width="1002" alt="Screen Shot 2023-02-05 at 2 19 16 PM" src="https://user-images.githubusercontent.com/60114072/216840151-7bac3068-1ae9-4711-a48f-633372329063.png">

  * 3.vCenter Server deployment target
    * Enter ESXi information, Click next
<img width="900" alt="Screen Shot 2023-02-05 at 2 24 00 PM" src="https://user-images.githubusercontent.com/60114072/216840342-ca5d5695-0a72-415c-b760-e7cc742610a5.png">

  * 4.Set up vCenter Server VM
    * Enter the info in the image below, Click next
<img width="688" alt="Screen Shot 2023-02-05 at 3 04 33 PM" src="https://user-images.githubusercontent.com/60114072/216842073-5d74c1ec-4481-482d-8a71-0e25419812aa.png">

  * 5.Select deployment size
    * Click next
<img width="692" alt="Screen Shot 2023-02-05 at 3 05 28 PM" src="https://user-images.githubusercontent.com/60114072/216842118-1a03886d-00cd-4bcd-95b4-8987fac3ff2e.png">

  * 6.Select datastore
    * Click enable thin disk mode, Click next
<img width="688" alt="Screen Shot 2023-02-05 at 3 06 28 PM" src="https://user-images.githubusercontent.com/60114072/216842169-08d9c654-5a11-45e5-aa4a-ecec6bf2ebea.png">

  * 7.Configure network settings
    * Network: 480-wan-PortGroup
    * IP Address: 10.0.17.3
    * Subnet Mark: 24
    * Default Gateway: 10.0.17.2
    * DNS Server: 10.0.17.4
    * Click next
<img width="694" alt="Screen Shot 2023-02-05 at 3 09 46 PM" src="https://user-images.githubusercontent.com/60114072/216842323-9437e409-ab38-4c86-95db-978b174c8a43.png">

  * 8.Ready to complete stage 1
    * Click Finish
<img width="692" alt="Screen Shot 2023-02-05 at 3 10 05 PM" src="https://user-images.githubusercontent.com/60114072/216842343-bd7f9bdd-26db-4f60-a4eb-11b6a8e280d7.png">

  * After your install finishes loading, you will see the following message, click continue
<img width="812" alt="Screen Shot 2023-02-05 at 3 23 39 PM" src="https://user-images.githubusercontent.com/60114072/216842925-9aad8219-a148-4cb7-bf11-db95ff8f7bb6.png">

* Stage 2 VMWare Install Wizard
  * 1.Introduction
    * Click next
  * 2.vcenter Server Configuration
<img width="808" alt="Screen Shot 2023-02-05 at 3 31 46 PM" src="https://user-images.githubusercontent.com/60114072/216843354-e5bdcde8-c575-4a57-957b-778fa46f75be.png">

  * 3.SSO Configuration
<img width="808" alt="Screen Shot 2023-02-05 at 3 38 57 PM" src="https://user-images.githubusercontent.com/60114072/216844573-111d32cd-c0c0-4c84-905f-078e5dd6b8e3.png">

  * 4.Configure CEIP
    * Uncheck the join the VMWARE Customer Experience Improvement Program
<img width="808" alt="Screen Shot 2023-02-05 at 3 39 51 PM" src="https://user-images.githubusercontent.com/60114072/216844629-e24cf8b0-352c-4c9a-b10b-2b3980f697b1.png">

  * 5.Ready to complete
    * Click finish

  * After your install finishes loading, you will see the following message, click on the vcenter link and log in
<img width="799" alt="Screen Shot 2023-02-05 at 4 23 32 PM" src="https://user-images.githubusercontent.com/60114072/216846827-f511e987-8241-41ec-acaa-0274fd568e74.png">

<img width="574" alt="Screen Shot 2023-02-05 at 4 27 13 PM" src="https://user-images.githubusercontent.com/60114072/216846988-80e96b0c-c12c-4321-b25a-955ae700916c.png">

## Setting up vsphere
* Once you are in your new vsphere, right click on the 10.0.17.3 server and select New Datacenter
<img width="788" alt="Screen Shot 2023-02-05 at 4 31 57 PM" src="https://user-images.githubusercontent.com/60114072/216847252-1745f0be-4eb3-4cf9-bdc9-c2fc06b30fbb.png">

* Name it 480-DevOps-DataCenter
<img width="817" alt="Screen Shot 2023-02-05 at 4 35 30 PM" src="https://user-images.githubusercontent.com/60114072/216847414-d4983a4d-db13-4812-8020-556cc5011a68.png">

* Right click on the Datacenter and click Add Host
<img width="1324" alt="Screen Shot 2023-02-05 at 4 36 02 PM" src="https://user-images.githubusercontent.com/60114072/216847430-bd981232-5ff2-401a-a38d-8173b0c57a06.png">

* Host Wizard:
  * 1.Name and location
<img width="797" alt="Screen Shot 2023-02-05 at 4 38 44 PM" src="https://user-images.githubusercontent.com/60114072/216847537-02f9839b-f78c-4622-840d-ca35c8599faf.png">

  * 2.Connection settings
<img width="793" alt="Screen Shot 2023-02-05 at 4 39 45 PM" src="https://user-images.githubusercontent.com/60114072/216847583-ed3763de-e575-4de7-ab31-8265eea72100.png">

  * 3.Host summary
    * No changes need to be made for this part
<img width="796" alt="Screen Shot 2023-02-05 at 4 42 00 PM" src="https://user-images.githubusercontent.com/60114072/216847676-a3070d92-4ff8-496d-954e-dd2965b4403c.png">

  * 4.Assign license
    * No changes need to be made for this part
<img width="795" alt="Screen Shot 2023-02-05 at 4 42 50 PM" src="https://user-images.githubusercontent.com/60114072/216847707-0f4492e1-e567-4f19-b510-79fe2b83c1e9.png">

  * 5.Lockdown mode
<img width="795" alt="Screen Shot 2023-02-05 at 4 43 36 PM" src="https://user-images.githubusercontent.com/60114072/216847757-38d03018-52ae-4056-81e9-8232bf1b2823.png">

  * 6.VM locaton
<img width="794" alt="Screen Shot 2023-02-05 at 4 43 54 PM" src="https://user-images.githubusercontent.com/60114072/216847768-91b5c194-e9b4-42f0-8ac0-b4aab0fa08eb.png">

  * 7.Ready to complete
<img width="797" alt="Screen Shot 2023-02-05 at 4 44 09 PM" src="https://user-images.githubusercontent.com/60114072/216847780-a024ccc9-9a5f-44bf-b9ce-e6c8faf1db77.png">

Milestone 3: Screenshot
<img width="1239" alt="Screen Shot 2023-02-07 at 11 11 19 PM" src="https://user-images.githubusercontent.com/60114072/217431499-44735de5-cc26-40a5-a136-ec1ee0372f66.png">