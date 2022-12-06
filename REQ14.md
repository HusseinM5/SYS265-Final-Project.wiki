# Requirement 14

Use Ansible to add a new Windows domain user.

## Configuration

First we will add `DC1` to `inventory.txt`:

![image](https://user-images.githubusercontent.com/90108325/204704740-84760d4b-e4d9-4988-ae73-74910a2b644d.png)

Create a file called `ansible.cfg` and the following to it:

![image](https://user-images.githubusercontent.com/90108325/204704827-a9c8e64e-5861-4a17-a776-e18d113564f6.png)

To start with you can clone `Domain_User.yml` found in this repository or create it based on the following image:

![image](https://user-images.githubusercontent.com/90108325/204704920-07da5422-8223-4d31-ae1e-52632ab3b0d9.png)

**(NOTE: WE DIDN'T SHOW ANY PASSWORDS IN ANY OF OUR CONFIGURATION FILES)**

After that you can run the following command to deploy our playbook:

```bash
$ ansible-playbook -i inventory.txt roles/Domain_User.yml -u apt-adm@apt.local --ask-pass
```

![image](https://user-images.githubusercontent.com/90108325/204704684-fdc857b5-a58f-46fc-8846-2534a8109b3d.png)

Now we can confirm that this worked by checking `Server Manager` in `MGMT1`:

![image](https://user-images.githubusercontent.com/90108325/204705285-647dd178-7d11-468b-a1d9-fab84ae521f6.png)

# TEST

Test Video can be found [here](https://drive.google.com/file/d/1tCW4LA_SWOeLS0lpkw9HbKZPtNPvN7dd/view?usp=sharing)