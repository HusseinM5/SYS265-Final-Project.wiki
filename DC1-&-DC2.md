## Configuring DC1

- Hostname: DC1-APT
- IP 172.16.1.11

Network configuration can be done using `sconfig`.

### Configuring the Active Directory

Use the following commands to install and deploy the Active Directory:

```powershell
> Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

> Install-ADDSForest -DomainName apt.local
```

To create a Domain Admin user use the following commands:
```powershell
> New-ADUser -Name <username> -Accountpassword (Read-Host -AsSecureString "AccountPassword") -Enabled $true
> Add-ADGroupMember -Identity "Domain Admins" -Members <username>
```

At this point make sure to join must of the machines and setup the DNS through MGMT1 before configuring DC2.


## Configuring DC2

- Hostname: DC2-APT
- IP 172.16.1.12

Network configuration can be done using `sconfig`.

### Configuring the Active Directory


Join the domain using `sconfig` then use the following commands to install and deploy the Active Directory:

```powershell
> Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

> Install-ADDSForest -DomainName apt.local
```

NOTE: Make sure to install the DNS Server on Both