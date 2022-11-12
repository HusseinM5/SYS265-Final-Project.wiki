# Group APT Final Project

## Final Project VMs


Our IP range: 10.0.16.10 | please use the .10 - 29 range

** Ali Ammendment we can use any  IP as we are on our own LAN **

There will have to be Server core vms doing multiple things dc1 + dfs2 & 

| VMName  | LAN IP | Description |
| --- | --- | --- |
| FW1  | 172.16.1.10 | pfsense Firewall|
| DC1-DFS1  | 172.16.1.11  | Server Core Domain Controller + Server Core File Server |
| DC2-DFS2  | 172.16.1.12  | Server Core Domain Controller + Server Core File Server|
| MGMT1  | 172.16.1.13  | Server GUI Domain Administration |
| MGMT2  | 172.16.1.14  | Ubuntu Ansible Controller |
| DHCP1  | Content Cell  | Ubuntu DHCP |
| DHCP2  | Content Cell  | Ubuntu DHCP |
| W1  | 172.16.1.20 | Windows workstation  |
| W2-UTIL  | 172.16.1.21  | CentOS Workstation + Application Server  |
| DOCKER  | Content Cell  | Ubuntu Docker Server |

## Requirements and Tests
________________________________________

* [rvtm](https://github.com/HusseinM5/SYS265-Final-Project/wiki/rvtm)
