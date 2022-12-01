## System Configuration

- Hostname: DOCKER-APT
- IP 172.16.1.22

To set the hostname run the following command:
```bash
$ sudo hostnamectl set-hostname docker-apt
```

Then you have to set `preserve_hostname` to `true` in `/etc/cloud/cloud.cfg`

## Network Configuration

Add the configuration below to `/etc/netplan/00-installer-config.yaml`:

![image](https://user-images.githubusercontent.com/90108325/205150668-a2582113-aeb9-4194-a6cf-1c1b3f6bb6c7.png)

Lastly just run the following command to apply the configuration:
```bash
$ sudo netplan apply
```

## Configuring Docker

Run the following commands to install docker and docker compose:

```
"Docker"

$ sudo apt update
$ sudo apt install apt-transport-https ca-certificates curl software-properties-common
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
$ sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
$ sudo apt install docker-ce

"Docker Compose"

$ sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
$ sudo chmod +x /usr/local/bin/docker-compose
```