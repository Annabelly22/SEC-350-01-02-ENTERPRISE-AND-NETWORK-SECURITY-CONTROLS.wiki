1. Netplan configuration
	We edit Netplan with the command: sudo nano /etc/netplan/00-installer-config.yaml
	Inside addresses we input the IP address of our server (CIDR notation is okay)
	Inside routes we configure gateway, should look like this:
				- to: default
				via: GATEWAY
	Inside nameservers we configure DNS servers:
				addresses: [IP ADDRESS OF DNS SERVER]
2. Port Forwarding and firewall adjustments for vyos
	We setup port forwarding and firewall adjustments for vyos with the following commands:
		set nat destination rule RULE_NUMBER description 'DESCRIPTION' (ex. Allow HTTP to Web server)
		set nat destination rule RULE_NUMBER destination port 'PORT' (ex. 80 for HTTP)
		set nat destination rule RULE_NUMBER inbound-interface eth0
		set nat destination rule RULE_NUMBER protocol tcp
		set nat destination rule RULE_NUMBER translation address 'ADDRESS_OF_WEB_SERVER'
		set nat destination rule RULE_NUMBER translation port 'PORT' (ex. 80 for HTTP)
	We also need to make sure the WAN-to-DMZ firewall is not blocking the connection:
		set firewall name WAN-to-DMZ rule 20 action 'accept'
		set firewall name WAN-to-DMZ rule 20 description 'DESCRIPTION' (ex. Allow SSH from WAN to DMZ)
		set firewall name WAN-to-DMZ rule 20 destination address '172.16.50.4'
		set firewall name WAN-to-DMZ rule 20 destination port 22
		set firewall name WAN-to-DMZ rule 20 protocol tcp
	Also:
		set service ssh listen-address 172.16.150.2 (to make sure that fw01 is only listening for SSH on the LAN interface)
		del service ssh listen-address 0.0.0.0
	Finally:
		commit
		save
3. Creation of a passwordless user on jump
	We create a passwordless user on jump with the following commands:
		sudo useradd -mk /etc/skel -s /bin/bash -d /home/annabel-jump annabel-jump
		cd /home/annabel-jump
		mkdir .ssh
		Then we can put the authorized keys in /home/annabel-jump/.ssh/authorized_keys
4. Key based SSH to the jump box
	We can use key based SSH to the jump box with the following commands:
		cd ~/keys on rw01 (if the directory doesn't exist we need to create it with mkdir)
		ssh-keygen -t rsa
		Then we go to MGMT01
		We can then use scp to transfer the key to MGMT01 from rw01
		We can then scp the key to jump
		We then add it to authorized_keys:
			sudo mv jump-annabel.pub > /home/annabel-jump/.ssh/authorized_keys
		Now we can SSH with no password into jump (from rw01 to eth0 address on fw01):
			cd ~/keys
			ssh -i annabel-jump annabel-jump@IP_ADDRESS
5. Agent installation on jump
	We first download the Wazuh agent on MGMT01
	We can then scp it to jump
	Then we deploy it on jump:
		sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='linux' dpkg -i ./wazuh-agent-4.3.11.deb
	Finally start the agent:
		sudo systemctl daemon-reload
		sudo systemctl enable wazuh-agent
		sudo systemctl start wazuh-agent