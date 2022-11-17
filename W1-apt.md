* Create apt-adm account

* Hostname set to w1-apt

* IP set to 172.16.1.20 (will change with DHCP)
   * Gateway 172.16.1.10
   * DNS is set to 172.16.1.10 until dc1 & 2 are set up.

* Using Chrome went to http://172.16.1.10 to access pfsense and follow through the gui half of firewall setup
   * set hostname as fw-apt
   * Doman: apt.local
   * Primary DNS: 8.8.8.8
   * RFC1918 Networks **Uncheck ** "Block private networks from entering via WAN"

* Join apt.local

* DNS prefered and alternate set to dc1 172.16.1.11 dc2 172.16.1.12

## Set W1 to use DHCP

go to ethernet0 IPv4 and set IP & DNS to automatic

![image](https://user-images.githubusercontent.com/90061680/202557901-c63969b0-ad5e-49f9-a5f5-b03541c5671c.png)

Run these commands to wipe and grab you IP, DNS and Default gateway you should see something like the screenshot below

```
ipconfig /release

ipconfig /renew
```
![image](https://user-images.githubusercontent.com/90061680/202558168-aeff796a-9d59-4af9-8773-d4b222900f8b.png)

check to make sure your IP, DNS and DHCP are properly set
```
ipconfig /all
```
![image](https://user-images.githubusercontent.com/90061680/202558261-74777f8f-f48e-497a-b48d-4a90f704a853.png)


