## Server Installation
1. We install the Wazuh server with the command:
curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i
We need to remember the username and password to access the dashboard or put it in the password manager.
Then we can access the dashboard at: https://<wazuh-dashboard-ip> (https://172.16.200.10)

2. We install the Wazuh agent by going to Agents screen.
We select the OS, version, architecture, Wazuh server address and the group.
We then copy the provided command to our client and run it.
After the agent installation we run the provided systemctl commands.
We should now see the agent in the Agents screen.

3. Wazuh agents are stored in: /var/ossec/etc
Some of the files in that directory include: localtime, ossec.conf, wpk_root.pem, internal_options.conf
The ossec.conf file contains the settings about the agent.
