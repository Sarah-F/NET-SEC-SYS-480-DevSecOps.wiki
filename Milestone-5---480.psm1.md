# Milestone 5 - 480.psm1

## License vcenter and vsphere/esxi using these [instructions](https://docs.google.com/document/d/1avQsHJE68A-znwjsP7YhQ_WI_Q9WXnDYJt_2qUdjw8g/edit?usp=sharing)

### Step 1. Register VMware IT Academy Account
  * If you are enrolled in a class that needs VMware software, you would (should) have received a welcome email from "info@itacademy.brightspace.com". Click the link in that email and then register your VMware IT Academy account.
<img width="610" alt="Screen Shot 2023-02-15 at 9 28 24 AM" src="https://user-images.githubusercontent.com/60114072/219055443-f6fd2224-fea0-442e-ab98-1b5d82b6f39f.png">

###  Step 2. Requesting a License from VMware/D2l Brightspace Site
* Once you have a VMware IT Academy account - you can request a license from the VMware IT Academy Software Licensing Brightspace Site: https://itacademy.vmware.com/catalog?pagename=Software-Licenses-Repository
* From that page, request the appropriate license: For NET/SEC/SYS-480 DevOps: vSphere 8.x Enterprise Plus and vCenter Server 8.x Standard
<img width="987" alt="Screen Shot 2023-02-15 at 9 30 13 AM" src="https://user-images.githubusercontent.com/60114072/219055941-c63cb4fe-03c0-4ecc-8b4f-8d2fcb86673c.png">

![image](https://user-images.githubusercontent.com/60114072/220655503-5cace882-ded7-41f2-8e66-7af3c587f619.png)

* The key will be emailed to you within 12 hours (usually much quicker). (While waiting, move on to installing vscode on xubuntu-wan

### Step 3. Applying License to ESXi Host
* Log into the vmware on xubuntu-wan, click the menu bar, select administration, go to licensing and select licenses
<img width="708" alt="Screen Shot 2023-02-18 at 7 36 14 PM" src="https://user-images.githubusercontent.com/60114072/219905692-3668462b-0bc1-436c-b80d-8cb03871fe3c.png">
* Select Add and copy the license keys from the e-mails
![image](https://user-images.githubusercontent.com/60114072/220666858-01035ba1-12a9-4bc4-9dc4-a10460472551.png)

### Assign vCenter License to vcenter
* In Licenses, Click Assets, Click vcenter server systems, Click the check mark next to vcenter.sarah.local, Click Assign License, Select your license, click ok
![image](https://user-images.githubusercontent.com/60114072/220668413-d6e92b0a-0b17-4719-a748-ce707eeb5dde.png)

### Assign vSphere License to ESXi
* In Licenses, Click Assets, Click hosts, Click the check mark next to your esxi server, Click Assign License, Select your license, click ok
![image](https://user-images.githubusercontent.com/60114072/220669040-359618e2-eb8e-4d91-904a-0781052f0879.png)


## Install vscode on xubuntu-wan as well as the powershell extension
* To install vscode (make sure that you are in "PS /home/user3"
```
pwsh
sudo snap install code --classic
```
<img width="929" alt="Screen Shot 2023-02-15 at 10 15 23 AM" src="https://user-images.githubusercontent.com/60114072/219068825-19144a86-56fa-48cc-acb3-2306cd898e45.png">

* Install Git and create repo
* https://phoenixnap.com/kb/how-to-install-git-on-ubuntu
* https://www.geeksforgeeks.org/how-to-install-configure-and-use-git-on-ubuntu/
* In xubuntu-wan, open terminal
```
pwsh
sudo apt install git
git config --global user.name "your_name"
git config --global user.email "email@address.com"
git config --list
```

* Commit your new code now, install git desktop to be able to commit, in terminal on xubuntu]
* https://gist.github.com/berkorbay/6feda478a00b0432d13f1fc0a50467f1
```
sudo wget https://github.com/shiftkey/desktop/releases/download/release-3.1.1-linux1/GitHubDesktop-linux-3.1.1-linux1.deb
ls
sudo dpkg -i GitHubDesktop-linux-3.1.1-linux1.deb
```
* Click on the Applications Menu (top left hand corner), open git desktop, log into your github account and clone your desired repository.

* Go back to the xubuntu-wan terminal
```
ls
cd Documents
cd GitHub
cd NET-SEC-SYS-480-DevSecOps
git status
ls
```
![image](https://user-images.githubusercontent.com/60114072/219093566-113d3faf-465f-45d0-a9e1-6e2281d2b713.png)

## Create Directory Structure for github repo
```
mkdir modules
cd modules
mkdir 480-utils
cd 480-utils
New-ModuleManifest -Path .\480-utils.psd1 -Author 'Sarah-F' -CompanyName 'Sarah Security' -RootModule '480-utils.psm1' -Description 'vsphere automation module for NET-SEC-SYS-480-DevSecOps'
ls
touch 480-utils.psm1
cd ../../ 
~ go back to NET-SEC-SYS-480-DevSecOps folder
code .
```

* The ```code .``` command opens visual studio code
![image](https://user-images.githubusercontent.com/60114072/219096091-b68a8122-688d-46f4-90c5-9f763cd5db07.png)
* in Visual Studio code install the powershell module
* In visual studio code we have an editor (the place where you write your code) and a terminal (where you can write and execute commands(, aka editor = top part, terminal = bottom part
* In visual studio code, in 480-utils,psm1, type the code below into the editor, then run/save the code
```
function 480Banner(){
    Write-host "Hello SYS480-Devops"
}
```
<img width="687" alt="Screen Shot 2023-02-15 at 8 40 46 PM" src="https://user-images.githubusercontent.com/60114072/219243210-fd35be2c-98d8-4b65-a25d-b58d786d0a07.png">

* In the Visual Studio, still on 480-utils.psm1 code terminal:
```
cd modules
$profile
code $profile
```
c
```
$env:PSModulePath = $env:PSModulePath + ":/home/user3/Documents/GitHub/NET-SEC-SYS-480-DevSecOps/modules"
```
<img width="1278" alt="Screen Shot 2023-02-15 at 8 37 51 PM" src="https://user-images.githubusercontent.com/60114072/219242262-ca642f36-229e-470c-9781-81a163323ba5.png">

* After opening VisualStudio code back up, in the terminal enter the following:
```
$env:PSModulePath
Import-Module '480-utils' -Force
480Banner
```
<img width="962" alt="Screen Shot 2023-02-15 at 8 41 33 PM" src="https://user-images.githubusercontent.com/60114072/219243453-d2ebd69c-69e6-46f3-91c0-686f4a1f8321.png">

* Click on the image scene in the menu bar and click commit
![image](https://user-images.githubusercontent.com/60114072/219083522-f2b6cf40-a48b-44e2-a386-1e5610f0fb85.png)

* In xubuntu-wan, in terminal
```
git commit -m 'commit'
```
<img width="567" alt="Screen Shot 2023-02-15 at 8 55 57 PM" src="https://user-images.githubusercontent.com/60114072/219247676-5799d1af-7d2d-4cf4-b50d-3edb4b0e57d0.png">

* Open Git Desktop, select repository, select push
<img width="439" alt="Screen Shot 2023-02-15 at 8 56 28 PM" src="https://user-images.githubusercontent.com/60114072/219247747-35d48367-42c2-42d2-8246-a48846de33ef.png">

* You should now see the stuff from visual studio code in your GitHub
<img width="766" alt="Screen Shot 2023-02-15 at 8 55 01 PM" src="https://user-images.githubusercontent.com/60114072/219247546-a51369d4-01ad-4916-bbdf-7199afbbfe1a.png">

* In visual studio code, in 480-utils,psm1, type the code below into the editor below the banner/the code already there, then run/save the code, and close and reopen visual code studio
```
function 480Connect([string] $server){
    $conn = $global:DefaultVIServer
    #are we already connected
    if ($conn){
        $msg = 'Already Connected to: {0}' -f $conn

        Write-Host -ForegroundColor Green $msg
    }
    else{
        $conn = Connect-VIServer -Server $server
        #if this fails, let Connect-VIServer handle the encryption
    }
}
```
<img width="847" alt="Screen Shot 2023-02-16 at 10 03 33 PM" src="https://user-images.githubusercontent.com/60114072/219539149-bbebf1c7-9346-4b4b-a87b-3a5af63cc028.png">

* In VisualStudio code, in the terminal enter the following:
```
Import-Module '480-utils' -Force
480Connect -server 'vcenter.sarah.local'
~enter vcenter creds
480Connect -server 'vcenter.sarah.local'
480Banner
```
<img width="835" alt="Screen Shot 2023-02-18 at 2 38 38 PM" src="https://user-images.githubusercontent.com/60114072/219884919-18b3bc91-3bf4-4cb2-948d-4c2b9dc77704.png">

### Adding a json file that executes the "480Connect -server 'vcenter.sarah.local'" command
* In vscode
```
touch 480driver.ps1
touch 480.json
```
* Open 480driver.ps1, import the 480utils command
```
Import-Module '480-utils' -Force
#Call the banner function
480Banner
```
* Open the 480.json file
```
{
    "vcenter_server" : "vcenter.sarah.local"
}
```

* In visual studio code, in 480-utils,psm1, type the code below into the editor below the code already there, then run/save the code
```
function Get-480Config([string] $config_path){
    Write-Host "Reading " $config_path
    $conf = $null
    if (Test-Path $config_path){
        $conf = (Get-Content -Raw -Path $config_path | ConvertFrom-Json)
        $msg = "Using configuration at {0}" -f $config_path
        Write-Host -ForegroundColor Green $msg
    }
    else{
        Write-Host -ForegroundColor "Yellow" "No Configurtion"
    }
    return $conf
}
```
* In visual studio, in the terminal, enter the followinh:
```
Import-Module '480-utils' -Force
$conf=Get-480Config -config_path "./480.json
$conf
pwd
```

* In visual studio code, go to the 480driver.ps1, type the code below into the editor below the code already there, then run/save the code
```
$conf = Get-480Config -config_path = "/home/user3/Documents/GitHub/NET-SEC-SYS-490-DevSecOps"
480Connect -server $conf.vcenter_server
```

* In visual studio, in the terminal, enter the following:
```
./480driver.ps1
```
<img width="621" alt="Screen Shot 2023-02-18 at 3 28 19 PM" src="https://user-images.githubusercontent.com/60114072/219895166-30f633ef-8bb6-49a4-8e13-86d65a6dec8c.png">

* In visual studio code, in 480-utils,psm1, type the code below into the editor below the code already there, then run/save the code
```
function Select-VM([string] $folder){
    $selected_vm=$null
    try{
        $vms = Get-VM -Location $folder
        $index =1
        foreach($vm in $vms){
            Write-Host [$index] $vm.name
            $index+=1
        }
        $pick_index = Read-Host "Which index number [x] do you wish to pick?"
        #480-TODO need to deal with an invalid index (consider making this check a function)
        $selected_vm = $vms[$pick_index -1]
        Write-Host "You picked " $selected_vm.name
        #note this is a full on vm object that we can interact with
        return $selected_vm
    }

    catch{
        Write-Host "Invalid Folder: $folder" -ForegroundColor "Red"
    }
}
```

* In visual studio, in the terminal, enter the following:
```
Import-Module '480-utils' -Force
select-vm -folder "BASEVM"
```
<img width="786" alt="Screen Shot 2023-02-18 at 6 32 41 PM" src="https://user-images.githubusercontent.com/60114072/219904103-ad6ad375-a11c-40d5-9a2a-531d984c4049.png">

* In visual studio code, in 480.json, type the code below into the editor below the code already there, then run/save the code (add the comma at the end of the line of code already there)
```
,
"vm_folder: : "BASEVM"
```
<img width="739" alt="Screen Shot 2023-02-18 at 7 20 22 PM" src="https://user-images.githubusercontent.com/60114072/219905326-db8f0491-dbea-4a3d-9dae-4a8c377ea9be.png">


* In visual studio code, in 480driver.ps1, type the code below into the editor below the code already there, then run/save the code (add the comma at the end of the line of code already there)
```
Write-Host "Selecting your VM"
Select-VM -folder "BASEVM"
```

* In visual studio, in the terminal, enter the following:
```
Import-Module '480-utils' -Force
./480driver.ps1
```



next steps

-go though the process of prompting the user / adding the info to the json on getting the code to add/create a linked clone

-paramters needed in the psm1 file
"esxi-host" : "192.168.7.31"
"default_network" : "480-WAN"


## Implement or improve upon the functions demonstrated
## Using what you know about PowerCLI now add functions to your 480Utils.psm1 module that allow you to do the following:
### Create a linked or full clone
#### Note, a full clone should be made from the "Base Snapshot" (which implies you create a temporary linked clone).  This is ideal for "live systems" that have a base snapshot in them like Server 2019 or vyos.
#### A linked clone from the "Base" snapshot
### Gather other parameters either interactively (Read-Host) or via your configuration file.
#### The esxi server on which this clone is to run
#### The datastore where the clone should be stored
#### It makes sense to ask the user the name of the new clone
### You should fail gracefully and let the user know if any parameters are in error.

## Demo Video:
* Show Licenses
* Show banner and cloner, ```./480driver.ps1``` in visual code studio 
* Show code