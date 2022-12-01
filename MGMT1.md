## Configuring MGMT1

- Hostname: MGMT1-APT
- IP 172.16.1.13

This could be configured through Server Manager or `sconfig`. Make sure to join it to the domain.

## Features to Install

- Group Policy Management
- Remote Administration Tools (AD DS ... Tools, DHCP Server Tools, DNS Server Tools, Remote Access Management tools)
- Install File Server Role on dc1-apt and dc2-apt
- Install DFS Management Tools feature as a Remote Server Admin tool for file services on mgmt1-apt
- Add DFS Replication server role to both dc1-apt and dc2-apt
- Group Policy Mgmt


## Redundant AD

Make sure to setup the lookup zones (both forward and reverse) on DC1 through DNS Manager. After adding DC2, you should be able to see a red flag related to deploying the active directory on DC2, click on it and in that wizard you will have to make sure that you add it to an existing domain with our domain admin credentials. The rest of the configuration can be left the same without editing anything.

## DFS Config

* In the DFS management console create a new DFS Namespace called 'dfsshare'
   * Allow all users to read & write
* Add a new folder called SYS265 in the DFS Namespace
   * Add `\\dc1-apt\dc1-dfs1   \\dc2-apt\dc2-dfs2 `to the Folder Targets
* Allow Replication & set the Primary Member to dc1-apt

* Once this is complete you have your DFS share

![image](https://user-images.githubusercontent.com/90061680/205155842-c6c5ee90-ee21-4179-a092-4813f553240c.png)




