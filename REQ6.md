# Requirement 6

Create an AD security group called linux-admins. Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements).

## Steps To Recreate

Open Powershell in DC1 and run the following commands to create a new user, new group, and add that user to the new group:
```powershell
> New-ADUser -Name "LinuxAdmin" -Accountpassword (Read-Host -AsSecureString "AccountPassword") -Enabled $true
> New-ADGroup -Name "linux-admins" -GroupCategory Security -GroupScope DomainLocal
> Add-ADGroupMember -Identity "linux-admins" -Members "LinuxAdmin"
```

To make sure they were created we can double check in MGMT1:

![image](https://user-images.githubusercontent.com/90108325/204670834-1c07ee18-88e8-4160-9181-81ce92f59161.png)

In any linux system that is joined to the domain create a file called `linuxadmins` under `/etc/sudoers.d/` and add the following to it:
![image](https://user-images.githubusercontent.com/90108325/204672030-04d0d155-5bd9-422f-984e-618be8470403.png)

# TEST

Now we should be able to ssh to that machine, and elevate to root without a password:

![image](https://user-images.githubusercontent.com/90108325/204672317-de519f3a-2247-491e-a1ee-4e321fbd99ce.png)

Test Video can be found [here](https://drive.google.com/file/d/1tCW4LA_SWOeLS0lpkw9HbKZPtNPvN7dd/view?usp=sharing)
