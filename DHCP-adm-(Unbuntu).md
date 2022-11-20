# Basic Configuration

On both machines add a new user called apt-adm and assign it a password and add it to the sudo users

```
adduser apt-adm

usermod -aG sudo username
```
execute the following commands and if `sudo whoami` returns root you are set

```
su apt-adm

sudo whoami
```

Create a new user and set a password for it then you could add it to the sudoers group:

```
# useradd deployer
# passwd deployer
# usermod -aG sudo deployer
```

We also want to make the `deployer` user able to get run commands with root privileges without typing the password so all we had to do is to create a new file in `/etc/sudoers.d/ansible` as can be seen in the following screenshot:

![image](https://user-images.githubusercontent.com/90108325/202822597-d8788fcc-452c-45ee-98e5-2a6f4735e0dd.png)

### set hostname

run the following to set dhcp1-apt & dhcp2-apt to set the hostname then access `cloud.cfg `and change `preserve_hostname: `to `true`

```
hostnamectl set-dhcp1-apt(your new hostname)

sudo vi /etc/cloud/cloud.cfg
```
![image](https://user-images.githubusercontent.com/90061680/202557341-eaeaa4bc-c33f-4f45-b3f5-2243110de48d.png)


## Network Config

run the following command and add the following config `172.16.1.15 `for dhcp1-apt `172.16.1.16` for dhcp2-apt

```
sudo nano /etc/netplan/00-installer-config.yaml
```
![image](https://user-images.githubusercontent.com/90061680/202548878-c2aa5e20-0e59-4ec5-97f0-0d28400ba19c.png)

run the following commands to apply the new settings and check for success

```
netplan apply

ip a
```
![image](https://user-images.githubusercontent.com/90061680/202549894-1855855d-5337-4d54-b3b5-b16567eedc6d.png)

# DHCP redundancy configuration

To begin configuring dhcp run the following on both servers
```
sudo apt get update
sudo apt-get install isc-dhcp-server -y
```
Once you have installed dhcp access the following file and copy the following (the highlighted parts of the second screenshot are the only changes necessary for your redundant secondary server 

```
sudo nano /etc/dhcp/dhcpd.conf
```
* Primary DHCP server setup
![image](https://user-images.githubusercontent.com/90061680/202552431-d8d119b4-5b15-45d7-a420-ac1dd528d7b9.png)

* Seondary DHCP server setup
![image](https://user-images.githubusercontent.com/90061680/202550962-52e3a0cb-8272-4afb-93ca-0642cd342650.png)

* [Unbuntu DHCP setup](https://vitux.com/how-to-setup-dhcp-server-on-ubuntu/)
* [Unbuntu DHCP Redundancy ](https://stevendiver.com/2020/02/21/isc-dhcp-failover-configuration/)