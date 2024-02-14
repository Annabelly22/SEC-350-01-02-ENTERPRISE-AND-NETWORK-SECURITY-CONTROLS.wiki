Although the date is set for EST, the specific log entry has no indication of the timezone or the year.
We fix this by commenting out a line in /etc/rsyslog.conf that contains RSYSLOG_TraditionalFileFormat (this applies to Ubuntu and Rocky Linux).
Then we restart the rsyslog service.
