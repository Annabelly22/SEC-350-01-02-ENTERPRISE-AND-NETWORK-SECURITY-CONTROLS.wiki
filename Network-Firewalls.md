1. We configure RIP with the following commands (CIDR notation is okay for the NETWORK):

	set protocols rip interface INTERFACE
	set protocols rip network NETWORK
	commit
	save
	
2. We create firewall zones with the following commands:
	set zone-policy zone NAME interface INTERFACE
	#We set a firewall zone to and from:
	set zone-policy zone NETWORK1 from NETWORK2 firewall name NETWORK2-to-NETWORK1
	
3. We create firewall rules with the following commands:
	set firewall name NETWORK1-to-NETWORK2 default-action 'drop' #drop everything
	set firewall name NETWORK1-to-NETWORK2 default-action 'drop' #enable logging
	#Making a new rule:
	set firewall name NETWORK1-to-NETWORK2 rule 10 action 'accept'
	set firewall name NETWORK1-to-NETWORK2 rule 10 description 'DESCRIPTION'
	set firewall name NETWORK1-to-NETWORK2 rule 10 destination address 'DESTINATIONADDRESS'
	set firewall name NETWORK1-to-NETWORK2 rule 10 destination port 'PORT'
	set firewall name NETWORK1-to-NETWORK2 rule 10 protocol 'tcp'
	
4. We debug firewall blocks with the following commands:
	tail -f /var/log/messages | grep WAN #We can change WAN to whatever we want
	cat /var/log/messages|grep PORT | head -1 #We can change PORT to whatever we want

5. We export vyos configurations with the following command (the most usable format):
	show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"

Commands I found useful:
	show zone #Will show all firewall zones
	show firewall name NAME #Will show firewall configuration with the specified NAME
