# Group APT Final Project


## Final Project VMs

Our IP range: (.10 - .29)

| VMName  | LAN IP | Description |
| --- | --- | --- |
| [FW](https://github.com/HusseinM5/SYS265-Final-Project/wiki/FW)   | 172.16.1.10 | Pfsense Firewall |
| [DC1](https://github.com/HusseinM5/SYS265-Final-Project/wiki/dc1-&-dc2) | 172.16.1.11  | Windows Server 2019 Server Core |
| [DC2](https://github.com/HusseinM5/SYS265-Final-Project/wiki/dc1-&-dc2) | 172.16.1.12  | Windows Server 2019 Server Core |
| [MGMT1](https://github.com/HusseinM5/SYS265-Final-Project/wiki/MGMT1)  | 172.16.1.13  | Server GUI Domain Administration |
| MGMT2   | 172.16.1.14  | Ubuntu Ansible Controller |
| DHCP1   | Content Cell  | Ubuntu DHCP |
| DHCP2   | Content Cell  | Ubuntu DHCP |
| DFS1    | Content Cell  | Windows Server 2019 Server Core |
| DFS2   | Content Cell  | Windows Server 2019 Server Core |
| [W1](https://github.com/HusseinM5/SYS265-Final-Project/wiki/W1-apt)  | 172.16.1.20 | Windows workstation  |
| W2-UTIL   | 172.16.1.21  | CentOS Workstation + Application Server  |
| DOCKER   | Content Cell  | Ubuntu Docker Server |


## RVTM

| Requirement | Description | Test |
| --- | --- | --- |
| 1 | Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1.  | 1 |
| 2 | DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1. | 2 |
| 3 | MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems. | 3 |

## Network Diagram

![](https://github.com/HusseinM5/SYS265-Final-Project/blob/main/images/FinalDiagram.png)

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


