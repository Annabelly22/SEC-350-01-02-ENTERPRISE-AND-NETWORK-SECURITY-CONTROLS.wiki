- We set the hostname with the following commands:

	configure
	set system host-name fw1-myname
	commit
	save
	exit 

- We set the interfaces with the following commands:

	configure
	set interfaces ethernet eth0 description SEC350-WAN
	commit
	save
	exit
We should always set the description on the interface.

- We set the gateway and DNS with the following commands:

	set protocols static route 0.0.0.0/0 next-hop GATEWAY
	set system name-server GATEWAY (we specify the IP address of the DNS server)
	commit
	save
	exit

- We set the NAT forwarding with the following commands:

	configure
	set nat source rule 10 description "NAT FROM DMZ to WAN"
	set nat source rule 10 outbound-interface eth0
	set nat source rule 10 source address 172.16.50.0/29
	set nat source rule 10 translation address masquerade
	commit
	save
	exit
	
- We set the DNS forwarding with the following commands:

	configure
	set service dns forwarding listen-address 172.16.50.2
	set service dns forwarding allow-from 172.16.50.0/29
	set service dns forwarding system
	commit
	save
	exit
