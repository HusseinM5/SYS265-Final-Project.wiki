# Group APT Final Project

## Final Project VMs


Our IP range: 10.0.16.10 | please use the .10 - 29 range

** Ali Ammendment we can use any  IP as we are on our own LAN **

There will have to be Server core vms doing multiple things dc1 + dfs2 & 

| VMName  | LAN IP | Description |
| --- | --- | --- |
| [fw-apt](https://github.com/HusseinM5/SYS265-Final-Project/wiki/fw-apt)   | 172.16.1.10 | pfsense Firewall|
| [dc1](https://github.com/HusseinM5/SYS265-Final-Project/wiki/dc1-&-dc2)--DFS-apt | 172.16.1.11  | Server Core Domain Controller + Server Core File Server |
| [dc2](https://github.com/HusseinM5/SYS265-Final-Project/wiki/dc1-&-dc2)--DFS2-apt   | 172.16.1.12  | Server Core Domain Controller + Server Core File Server|
| [mgmt1-apt](https://github.com/HusseinM5/SYS265-Final-Project/wiki/mgmg1-apt-(Windows))  | 172.16.1.13  | Server GUI Domain Administration |
| MGMT2-apt   | 172.16.1.14  | Ubuntu Ansible Controller |
| DHCP1-apt   | Content Cell  | Ubuntu DHCP |
| DHCP2-apt   | Content Cell  | Ubuntu DHCP |
| W1-apt   | 172.16.1.20 | Windows workstation  |
| W2-UTIL-apt   | 172.16.1.21  | CentOS Workstation + Application Server  |
| DOCKER-apt   | Content Cell  | Ubuntu Docker Server |

## Requirements and Tests
________________________________________

* [rvtm](https://github.com/HusseinM5/SYS265-Final-Project/wiki/rvtm)

### Order of Configuration & Assignments
* fw1-apt
* mgmt1-apt
* dc1, dc2-apt
* w1, w2-apt
* mgmt2-apt
* dhcp1, dhcp2-apt
* util-apt
* dfs1, dfs2-apt
* docker-apt


