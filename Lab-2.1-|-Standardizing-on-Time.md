### Standardizing on time within rw01-kerry

![{3B1E9475-31ED-42DC-8438-B4A861CDBFF2}](https://github.com/user-attachments/assets/47241626-d844-44a2-94cf-7122fa3dfded)

This shows the current time and date in EST, but the specific log entry that may or may not be forwarded to a log server has no indication of the time zone or the year. This is fixed in the step below:

![{23C131C7-6338-42E6-9CAC-66A73F9A0806}](https://github.com/user-attachments/assets/c6720ade-d1fa-48bf-8f1e-b5d7841cfb09)

By commenting out **$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat**, we enable high precision timestamps, as rsyslog by default does **NOT**. 

This shows two log tests after restarting rsyslog using **systemctl restart rsyslog**.

### Deliverable 1.  Provide a screenshot similar to the one below that shows increased fidelity as well as timezone/offset information on rw01.

![{C3B26C0F-4E64-43CD-B497-896E6B5B3F99}](https://github.com/user-attachments/assets/9ec78f8e-51bd-401d-a944-803b78d5884a)

### Standardizing time within web01-kerry

Perform the same step by going into the rsyslog.conf file and commenting out **module(load="builtin:omfile" Template="RSYSLOG_TraditionalFileFormat")**

![{C8D17E5E-E57F-449B-9EF5-8EAF5E1E08FD}](https://github.com/user-attachments/assets/95fb8c6a-d44c-4c69-93a3-5572743e7034)

### Deliverable 2.  Provide a screenshot similar to the one below that shows increased fidelity as well as timezone/offset information for web01.  The rsyslog.conf line to comment might look slightly different from rw01.

![{A2028FD1-3013-4ABC-9A7B-F8A3D49D644F}](https://github.com/user-attachments/assets/1f8bdbdd-0539-4b1b-887e-58bebca31c99)

### Standardizing time within log01-kerry

Once again, perform the same step by going into the rsyslog.conf file and commenting out **$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat**

![{C076AD16-F236-49F3-BB7A-78E53D43D4F0}](https://github.com/user-attachments/assets/71a17a76-e908-4ffc-8cbf-5ce481d5c5b0)

### Deliverable 3.  Provide a screenshot similar to the one below that shows increased fidelity as well as timezone/offset information for log01.

![{402CCC4A-34E3-41E0-A07F-0855EC2FF6F9}](https://github.com/user-attachments/assets/c1ce5c6a-9164-4033-bc05-51c265ea078a)
