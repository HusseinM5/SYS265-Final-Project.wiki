## Configuring MGMT1

- Hostname: MGMT1-APT
- IP 172.16.1.13

This could be configured through Server Manager or `sconfig`. Make sure to join it to the domain.

## Features to Install

- Group Policy Management
- Remote Administration Tools (AD DS ... Tools, DHCP Server Tools, DNS Server Tools, Remote Access Management tools)


## Redundant AD

Make sure to setup the lookup zones (both forward and reverse) on DC1 through DNS Manager. After adding DC2, you should be able to see a red flag related to deploying the active directory on DC2, click on it and in that wizard you will have to make sure that you add it to an existing domain with our domain admin credentials. The rest of the configuration can be left the same without editing anything.