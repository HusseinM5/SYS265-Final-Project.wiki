# Requirement 11

Use Ansible to install an apt-package.

## Configure

On MGMT2 create a the following yaml file:

![image](https://user-images.githubusercontent.com/90108325/204675283-3d262a96-bb4a-4ce7-bac6-5b3fce10a02f.png)

This will install `net-tools` using `apt` on only Ubuntu based hosts. After that run the following command to deploy the role:

```bash
$ ansible-playbook -i inventory.txt roles/apt.yml
```

![image](https://user-images.githubusercontent.com/90108325/204675477-06f709c4-da80-4ff8-b3e5-e87dd8afa309.png)

To confirm it work go to DHCP1/DHCP2 (They are a Ubuntu hosts) and run `ifconfig`:

![image](https://user-images.githubusercontent.com/90108325/204675724-907ae95b-edb1-4b5d-b243-069295f78ec3.png)

# TEST

Test Video can be found [here](https://drive.google.com/file/d/1tCW4LA_SWOeLS0lpkw9HbKZPtNPvN7dd/view?usp=sharing)
