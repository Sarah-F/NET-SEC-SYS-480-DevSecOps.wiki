# Milestone 9 - Blue1.local
## Prerequisites
### Downloading isos to ESXi
* Open cmd prompt and ssh into ESXi serve, then cd into the isos folder you made
```
ssh root@192.168.7.31
cd vmfs/volumes/datastore1-super21/isos
wget http://192.168.3.120:8000/SW_DVD5_WIN_ENT_LTSC_2019_64BIT_English_-2_MLF_X22-05056.ISO
wget http://192.168.3.120:8000/SW_DVD9_Win_Server_STD_CORE_2019_1909.4_64Bit_English_DC_STD_MLF_X22-29333.ISO
```