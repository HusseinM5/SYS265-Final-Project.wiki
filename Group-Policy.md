# Requirement 8 - Remote Desktop
* In the Group Policy Management select your domain and `create a GPO in the domain`
* Name it "Enable Remote Desktop"
* Edit the new GPO and navigate to ` Computer Configuration > Policies > Administrative Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections.`
   * right click “Allow users to connect remotely by using Remote Desktop Services” and edit it to Enabled, then apply and ok

* Next Allow Port 3389 for RDP through Windows Firewall
* Navigate to `Computer Configuration > Windows Settings > Security Settings > Windows Defender Firewall with Advanced Security > Inbound Rules`
* Right click Inbound Rules and create a new Rule
* Choose the Port option for Rule type, Then Select TCP and specific local port and enter 3389
* Allow the Connection and finish the rule
* Run `gpupdate` through PowerShell on your target machines to add the new group policy rule 

# Requirement 9 - Wallpaper

* In the Group Policy Management select your domain and `create a GPO in the domain`
* Name it "Desktop Wallpaper"
* Edit your new GPO and navigate to `User Configuration > Administrative Templates > Desktop, and then click Desktop`
* Select Desktop Wallpaper and Enable it, Add the file path to the desired wallpaper and apply

# Requirement 10 - DFS

Open `Group Policy Management`, and create a new `GPO` under `apt.local`, then edit it and go to `User Configuration/Windows Settings/Folder Redirection`. In that menu select the home directories that is needed for this requirement and set the following:

- **Setting:** Basic - Redirect everyone's folder ...
- **Target folder location:** Create a folder for each user ...
- **Root Path:** Set this one to your DFS share in our case we set it to `\\dc1-apt\dc1-dfs1`

![image](https://user-images.githubusercontent.com/90108325/205523823-5d29fe0f-c0a1-44d2-b9b0-a057f0224f1d.png)

Then in the main menu of the `Group Policy Management` go to the `Security Filtering` and add only the Groups, Machine accounts or users you want that GPO to apply to:

![image](https://user-images.githubusercontent.com/90108325/205524185-d3fbb681-20ef-4f9c-9416-7a7c9126480c.png)


# TEST

Test Video can be found [here](https://drive.google.com/file/d/1tCW4LA_SWOeLS0lpkw9HbKZPtNPvN7dd/view?usp=sharing)