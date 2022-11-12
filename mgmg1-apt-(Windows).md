* Add new User: apt-adm

* IP address is set to 172.16.1.13

* DNS is set to 172.16.1.10 (Until dc1 & dc2 are set up)


### After dc1 & dc2 setup

* Setup DNS Manager: Add Reverse Lookup Zone 172.16.1
   * Add machines to DNS network

* Join apt.local after dc1 setup

* Add domain user through:
![image](https://user-images.githubusercontent.com/90061680/201487674-f933913e-4b59-444d-b855-e0fe64d3b872.png)

* right-click on the user (apt-adm in this case) select properties ==> add to a group ==> enter Domain Admins as the object name ==> check Names ==> ok

* DNS is set to

*



