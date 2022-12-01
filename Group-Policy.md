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



