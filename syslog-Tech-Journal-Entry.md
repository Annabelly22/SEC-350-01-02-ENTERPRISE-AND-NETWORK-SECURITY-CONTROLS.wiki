How we create a rsyslog server (assuming rsyslog is installed):
	
	First, we need to open the ports 514 TCP and UDP with the commands:
	- sudo firewall-cmd --add-port=514/tcp
	- sudo firewall-cmd --add-port=514/udp
	- sudo firewall-cmd --runtime-to-permanent
	Then we modify the /etc/rsyslog.conf to receive syslog messages over ports 514 tcp and udp (we uncomment the lines under "Provide UDP syslog reception" and "Provides TCP syslog reception")
	We restart the rsyslog service.
	We can now check if rsyslog is listening appropriately to ports 514 UDP and TCP. (netstat -tupan | grep 514)

How we create a rsyslog client (assuming rsyslog is installed):
	
	First, we create a file /etc/rsyslog.d/sec350.conf and add the following contents to it:
	user.notice @172.16.50.5
	172.16.50.5 is the address of our remote rsyslog server
	Now we restart the rsyslog service.
	We can now check if the logging is working with commands:
	- logger -t test TESTLOGGING (on the client)
	- sudo tail /var/log/messages (on the server)
	We should see the TESTLOGGING line.
	