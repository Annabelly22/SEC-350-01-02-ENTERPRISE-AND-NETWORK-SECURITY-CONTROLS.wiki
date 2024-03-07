OSQuery


1. INSTALLATION ON ROCKY LINUX

We need to run the following commands:
curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery
sudo yum-config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo
sudo yum-config-manager --enable osquery-s3-rpm-repo
sudo yum install osquery

1.1. CONFIGURATION

We need to copy this into /etc/osquery/osquery.conf

{
    "options": {
        "config_plugin": "filesystem",
        "logger_plugin": "filesystem",
        "utc": "true"
    },

    "schedule": {
        "system_info": {
        "query": "SELECT hostname, cpu_brand, physical_memory FROM system_info;",
        "interval": 3600
        },
        "high_load_average": {
        "query": "SELECT period, average, '70%' AS 'threshold' FROM load_average WHERE period = '15m' AND average > '0.7';",
        "interval": 900,
        "description": "Report if load charge is over 70 percent."
        },
        "low_free_memory": {
        "query": "SELECT memory_total, memory_free, CAST(memory_free AS real) / memory_total AS memory_free_perc, '10%' AS threshold FROM memory_info WHERE memory_free_perc < 0.1;",
        "interval": 1800,
        "description": "Free RAM is under 10%."
        }
    },

    "packs": {
        "osquery-monitoring": "/opt/osquery/share/osquery/packs/osquery-monitoring.conf",
        "incident-response": "/opt/osquery/share/osquery/packs/incident-response.conf",
        "it-compliance": "/opt/osquery/share/osquery/packs/it-compliance.conf",
        "vuln-management": "/opt/osquery/share/osquery/packs/vuln-management.conf",
        "hardware-monitoring": "/opt/osquery/share/osquery/packs/hardware-monitoring.conf",
        "ossec-rootkit": "/opt/osquery/share/osquery/packs/ossec-rootkit.conf"
    }
}

After this enable and start the osquery Daemon:

systemctl enable osqueryd
systemctl start osqueryd


After that we need to enable OSQuery in the agent, we can use this sample configuration in /var/ossec/etc/ossec.conf:

<wodle name="osquery">
    <disabled>no</disabled>
    <run_daemon>yes</run_daemon>
    <bin_path>/usr/bin</bin_path>
    <log_path>/var/log/osquery/osqueryd.results.log</log_path>
    <config_path>/etc/osquery/osquery.conf</config_path>
    <add_labels>no</add_labels>
    <pack name="custom_pack">/path/to/custom_pack.conf</pack>
</wodle>

2. FEATURES

	•	simplifies the process of understanding your infrastructure by exposing an operating system as a high-performance relational database
	•	collection of rich datasets for multiple use cases
	•	OSQuery can help any security team with threat hunting, forensics, and intrusion detection by providing real-time views of every running process and network connection




3. INTEGRATION WITH WAZUH

OSQuery can be enabled by going to Wazuh → Settings → Osquery
We then need to restart the agent:

sudo systemctl restart wazuh-agent.service


4. TRIGGERING OF AN EVENT THAT IS PICKED UP BY OSQuery
OSQuery detects the reverse shell and sends it to Wazuh (Modules → OSQuery → Events)


5. PROS & CONS

PROS:

	•	good security practices
	•	customizable
	•	exposes teams to new endpoint data to which they never had access

CONS:

	•	cost of data storage (approximately 110MB are transmitted from each endpoint per day)
	•	translating the data for vulnerability management and threat investigation
	•	need for query optimization (computing resources)
