# Requirement 12

Use Ansible to install a yum package.

## Configure

On MGMT2 create a the following yaml file:

![image](https://user-images.githubusercontent.com/90108325/204676978-07f6065a-1364-4220-9dff-cff193b6eb3d.png)

This will install `net-tools` using `yum` on only CentOS based hosts. After that run the following command to deploy the role:
```bash
$ ansible-playbook -i inventory.txt roles/yum.yml
```

![image](https://user-images.githubusercontent.com/90108325/204677176-f4d7d221-34bf-4b09-9ae1-79af0eb362e2.png)

To confirm it work go to `w2` (They are a CentOS hosts) and run ifconfig:

![image](https://user-images.githubusercontent.com/90108325/204677414-836eaa9b-b4bf-4cdb-82a5-a658eea1b574.png)

# TEST

Test Video can be found [here](https://drive.google.com/file/d/1tCW4LA_SWOeLS0lpkw9HbKZPtNPvN7dd/view?usp=sharing)