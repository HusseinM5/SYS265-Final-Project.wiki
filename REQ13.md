# Requirement 13

Use Ansible to add a new Linux local user can be an SSH user or one with a password.

## Configuration

You can find the Ansible playbook under the ansible directory in this repository or you can find it below:

![image](https://user-images.githubusercontent.com/90108325/204681614-bce48a69-25f8-49d6-9cc1-e3de89b03352.png)


Run the following command to deploy the playbook:

```
$ ansible-playbook -i inventory.txt roles/Add-linux-user.yml
```

![image](https://user-images.githubusercontent.com/90108325/204681496-85aa18d4-b38f-407b-b856-0e0424198628.png)

# TEST

Now you should be able to ssh using the username and password you provided to Ansible:

![image](https://user-images.githubusercontent.com/90108325/204681799-80dc3b06-8cb1-4ecb-9289-8391f1dcdb10.png)

Test Video can be found [here](https://drive.google.com/file/d/1tCW4LA_SWOeLS0lpkw9HbKZPtNPvN7dd/view?usp=sharing)