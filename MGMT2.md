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

## General configuration

Create a new user and set a password for it then you could add it to the sudoers group:

```
# useradd deployer
# passwd deployer
# usermod -aG sudo deployer
```

We also want to make the `deployer` user able to get run commands with root privileges without typing the password so all we had to do is to create a new file in `/etc/sudoers.d/ansible` as can be seen in the following screenshot:

![image](https://user-images.githubusercontent.com/90108325/202822597-d8788fcc-452c-45ee-98e5-2a6f4735e0dd.png)

Generate a ssh key for the `deployer` user using `ssh-keygen`. Then after creating the `deployer` user on `DHCP1`, `DHCP2`, and `UTIL` use `ssh-copy-id` to copy the key to all of them:

```
$ ssh-copy-id deployer@DHCP1-apt
$ ssh-copy-id deployer@DHCP2-apt
$ ssh-copy-id deployer@w2
```

## Configuring Ansible

You can download ansible using the following command:

```
# apt install ansible sshpass python3-paramiko
```

We created a directory called `ansible` in `deployer` home directory. This folder will contain all the ansible playbooks and configuration. Here is our `inventory.txt`:

![image](https://user-images.githubusercontent.com/90108325/202823203-87190ca5-587c-4212-8114-360bfc307902.png)

**Note:** This is the inventory content at the time of writing this configuration.

To test if our connection is working we first have to run the following commands:

```
$ eval $(ssh-agent)
$ ssh-add -t 14400
```
Then run the following ansible command:
```
$ ansible all -m ping -i inventory.txt
```

This what the result should looks like:

![image](https://user-images.githubusercontent.com/90108325/202824062-f2997737-1927-4f63-bd90-b1b8e4ad4521.png)

## Deploying a program to w2

I will deploy Nginx because that what I used during the labs. So first download the required files using this command:

```
$ ansible-galaxy install suzuki-shunsuke.nginx_centos -p roles/
```

Create a file in `roles/` called `nginx.yml`, and put the following in it:

![image](https://user-images.githubusercontent.com/90108325/202825091-c30367c8-0b66-46d4-88b3-14db06173ad6.png)

Notice that it will only be installed on `W2` which is also our `UTIL` VM. After that run the following command:

```
$ ansible-playbook -i inventory.txt roles/nginx.yml
```
You should see something similar to this:

![image](https://user-images.githubusercontent.com/90108325/202825076-8c1904d8-c098-4c99-919a-3d184160a2c3.png)

To confirm it is working just `curl` the web page:

![image](https://user-images.githubusercontent.com/90108325/202825247-fc9d975b-565a-4f17-aa52-4f076555bd88.png)
