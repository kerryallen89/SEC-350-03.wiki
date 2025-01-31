### Standardizing on time within rw01-kerry

![{3B1E9475-31ED-42DC-8438-B4A861CDBFF2}](https://github.com/user-attachments/assets/47241626-d844-44a2-94cf-7122fa3dfded)

This shows the current time and date in EST, but the specific log entry that may or may not be forwarded to a log server has no indication of the time zone or the year. This is fixed in the step below:

![{23C131C7-6338-42E6-9CAC-66A73F9A0806}](https://github.com/user-attachments/assets/c6720ade-d1fa-48bf-8f1e-b5d7841cfb09)

By commenting out **$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat**, we enable high precision timestamps as rsyslog by default does **NOT**.