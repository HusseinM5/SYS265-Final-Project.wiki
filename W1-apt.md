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
