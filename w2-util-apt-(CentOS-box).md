* Add apt-adm user
   * give root permissions

## Configure Network
* Use `sudo nmtui` to configure networking
   * set ip to 172.16.1.21
   * set gateway to 172.16.1.10
   * set DNS servers to 172.16.1.11 and 172.16.1.12
   * set hostname to w2-apt

##  Adding w2 to the active directory

To add w2 to the domain you have to run the command below first to make sure all the required packages are installed:

```bash
$ sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd
```

Now to join the domain run the following command (make sure to use a user that is in the domain admins group):
```bash
$ sudo realm join --user=<Domain-User>@<Your-Domain> <Your-Domain>
```

To make sure it was joined successfully run this command:
```bash
$ sudo realm list
```

# Configure DHCP

* Run the following command and edit your connection
* Change IPv4 Configuration to `Automatic`
* Then Remove your address
```
sudo nmtui
```
![image](https://user-images.githubusercontent.com/90061680/202554092-51bd64a6-1e3e-44ae-9bc4-d243732aaaf0.png)

* press ok and go back to the manager and activate a connection, toggle it then exit nmtui

* run the following command and check for an ip within the set range (.100 - .150 for us)
```
ip a
```
![image](https://user-images.githubusercontent.com/90061680/202554987-64d8b95f-6dd9-4d13-bf79-2751123e8fe3.png)

## Ansible related Configuration

Create a new user and set a password for it then you could add it to the sudoers group:

```
# useradd deployer
# passwd deployer
# usermod -aG sudo deployer
```

We also want to make the `deployer` user able to get run commands with root privileges without typing the password so all we had to do is to create a new file in `/etc/sudoers.d/ansible` as can be seen in the following screenshot:

![image](https://user-images.githubusercontent.com/90108325/202822597-d8788fcc-452c-45ee-98e5-2a6f4735e0dd.png)



