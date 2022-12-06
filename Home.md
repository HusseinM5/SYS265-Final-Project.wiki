# Group APT Final Project


## Final Project VMs

Our IP range: (.10 - .29)

| VMName  | LAN IP | Description |
| --- | --- | --- |
| [FW](https://github.com/HusseinM5/SYS265-Final-Project/wiki/FW)   | 172.16.1.10 | Pfsense Firewall |
| [DC1](https://github.com/HusseinM5/SYS265-Final-Project/wiki/dc1-&-dc2) | 172.16.1.11  | Windows Server 2019 Server Core |
| [DC2](https://github.com/HusseinM5/SYS265-Final-Project/wiki/dc1-&-dc2) | 172.16.1.12  | Windows Server 2019 Server Core |
| [MGMT1](https://github.com/HusseinM5/SYS265-Final-Project/wiki/MGMT1)  | 172.16.1.13  | Server GUI Domain Administration |
| [MGMT2](https://github.com/HusseinM5/SYS265-Final-Project/wiki/MGMT2)   | 172.16.1.14  | Ubuntu Ansible Controller |
| [DHCP1](https://github.com/HusseinM5/SYS265-Final-Project/wiki/DHCP-adm-(Unbuntu)) | 172.16.1.15  | Ubuntu DHCP |
| [DHCP2](https://github.com/HusseinM5/SYS265-Final-Project/wiki/DHCP-adm-(Unbuntu)) | 172.16.1.16  | Ubuntu DHCP |
| [DFS1](https://github.com/HusseinM5/SYS265-Final-Project/wiki/MGMT1#dfs-config)    | 172.16.1.11  | Windows Server 2019 Server Core |
| [DFS2](https://github.com/HusseinM5/SYS265-Final-Project/wiki/MGMT1#dfs-config)   | 172.16.1.12  | Windows Server 2019 Server Core |
| [W1](https://github.com/HusseinM5/SYS265-Final-Project/wiki/W1-apt)  | 172.16.1.20 | Windows workstation  |
| [W2-UTIL](https://github.com/HusseinM5/SYS265-Final-Project/wiki/w2-util-apt-(CentOS-box))  | 172.16.1.21  | CentOS Workstation + Application Server  |
| [DOCKER](https://github.com/HusseinM5/SYS265-Final-Project/wiki/DOCKER)   | 172.16.1.22  | Ubuntu Docker Server |
| [W3](https://github.com/HusseinM5/SYS265-Final-Project/wiki/w3)   | 172.16.1.23  | Windows Server 2019 |

## Milestones

| Milestone | Description |
| --- | --- |
| [Milestone 1](https://github.com/HusseinM5/SYS265-Final-Project/wiki/Milestone1) | Milestone Deliverables |
| [Milestone 2](https://github.com/HusseinM5/SYS265-Final-Project/wiki/Milestone2) | Milestone Deliverables |
| [Milestone 3](https://github.com/HusseinM5/SYS265-Final-Project/wiki/Milestone3) | Milestone Deliverables (Final) |


## RVTM


| Requirement | Description | Test |
| --- | --- | --- |
| 1 | Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1.  | [1](https://drive.google.com/file/d/1vwtvEihKUvpZsuk-gDzQa1VCfit0wzvS/view?usp=sharing) |
| 2 | DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1. | [2](https://drive.google.com/file/d/1ZMud7rB2QOc8YcZsK2t3b1u11ez6HPIN/view?usp=share_link) |
| 3 | MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems. | [3](https://drive.google.com/file/d/1ZMud7rB2QOc8YcZsK2t3b1u11ez6HPIN/view?usp=share_link) |
| 4 | Util will be a system that you can provision with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util, using an Ansible playbook. | [4](https://drive.google.com/file/d/1ZMud7rB2QOc8YcZsK2t3b1u11ez6HPIN/view?usp=share_link) |
| 5 | MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure.  Your domain should be your groupname.local.  Join all Windows systems to the domain and at least one of your Linux systems. | [5](https://drive.google.com/file/d/1vwtvEihKUvpZsuk-gDzQa1VCfit0wzvS/view?usp=sharing) |
| 6 | Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements). | [6](https://github.com/HusseinM5/SYS265-Final-Project/wiki/REQ6) |
| 7 | Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!) | [7](https://github.com/HusseinM5/SYS265-Final-Project/wiki/REQ7) |
| 8 | Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another. | [8](https://github.com/HusseinM5/SYS265-Final-Project/wiki/Group-Policy#requirement-8---remote-desktop) |
| 9 | Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1. | [9](https://github.com/HusseinM5/SYS265-Final-Project/wiki/Group-Policy#requirement-9---wallpaper) |
| 10 | Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share | [10](https://github.com/HusseinM5/SYS265-Final-Project/wiki/Group-Policy#requirement-10---dfs) |
| 11 | Use Ansible to install an apt-package. | [11](https://github.com/HusseinM5/SYS265-Final-Project/wiki/REQ11) |
| 12 | Use Ansible to install a yum package. | [12](https://github.com/HusseinM5/SYS265-Final-Project/wiki/REQ12) |
| 13 | Use Ansible to add a new Linux local user can be an SSH user or one with a password. | [13](https://github.com/HusseinM5/SYS265-Final-Project/wiki/REQ13) |
| 14 | Use Ansible to add a new Windows domain user. | [14](https://github.com/HusseinM5/SYS265-Final-Project/wiki/REQ14) |

## Network Diagram

![](https://github.com/HusseinM5/SYS265-Final-Project/blob/main/images/FinalDiagramFinal.png)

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
* w3-apt


