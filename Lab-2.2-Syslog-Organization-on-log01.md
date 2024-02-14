Although the date is set for EST, the specific log entry does not indicate the timezone or the year.
We fix this by commenting out a line in /etc/rsyslog.conf that contains RSYSLOG_TraditionalFileFormat (this applies to Ubuntu and Rocky Linux).
Then we restart the rsyslog service.
