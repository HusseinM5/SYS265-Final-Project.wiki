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