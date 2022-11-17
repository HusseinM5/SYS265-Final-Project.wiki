## Configuring MGMT2

- Hostname: mgmt2-apt
- IP 172.16.1.14

## Network Config

To set the hostname use the following command:

```bash
$ sudo hostnamectl mgmt2-apt
```
We also have to set `preserve_hostname` to `true` in `/etc/cloud/cloud.cfg`

Start by using this command to edit the network configuration:

```bash
$ sudo nano /etc/netplan/00-installer-config.yaml
``` 

Then you can just add what is in the following screenshot:

![image](https://user-images.githubusercontent.com/90108325/202554231-57e8a3b8-77eb-49d7-bf9d-cc781a3ea79f.png)

After that to apply the network configuration just run the below command:

```bash
$ sudo netplan apply
```

## System configuration

Create a new user and set a password for it:

```
# useradd deployer
# passwd deployer
```