set interfaces ethernet eth0 address '172.16.150.3/24' <br>
set interfaces ethernet eth0 description 'SEC350-LAN'  <br>
set interfaces ethernet eth1 address '172.16.200.2/28'  <br>
set interfaces ethernet eth1 description 'SEC350-MGMT'  <br>
set protocols rip interface eth0 <br>
set protocols rip network '172.16.200.0/28' <br>
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2  <br>
set service dns forwarding allow-from '172.16.200.0/28'  <br>
set service dns forwarding listen-address '172.16.150.2'  <br>
set service dns forwarding listen-address '172.16.200.2'  <br>
set service dns forwarding system <br>
set service ssh listen-address '0.0.0.0' <br>
set system host-name 'fw-mgmt-annabel' <br>
set system name-server '172.16.150.2' <br>
![image](https://github.com/Annabelly22/SEC-350-01-02-ENTERPRISE-AND-NETWORK-SECURITY-CONTROLS/assets/89802550/c0b60a6a-f872-43e7-bbf7-1040ab3b1d10)
