### How to Install Syslog on Web01 and Log01:
````
sudo yum install rsyslog

sudo systemctl status rsyslog
````
### Firewall Rules for Rsyslog on Log01:
````
sudo firewall-cmd --permanent --add-port=514/tcp

sudo firewall-cmd --permanent --add-port=514/udp

sudo firewall-cmd --reload
````
### How to Edit /etc/rsyslog.conf:
````
sudo nano /etc/rsyslog.conf
````
* Note: If you want to use VIM instead you can use `sudo vim /etc/rsyslog.conf`

### Uncomment the following lines:

![image](https://github.com/user-attachments/assets/affbec1f-f022-4585-b356-36b00d2f3a8d)

* This is done by removing the hashtags before each line

**Then restart rsyslog:**
````
sudo systemctl restart rsyslog
````
### Create a new conf file:
````
sudo nano /etc/rsyslog.d/sec350.conf

user.notice @172.16.50.5
````
**Then restart rsyslog once again**

### Testing:
**On Log01:**
````
sudo tail -f /var/log/messages
````
**On Web01:**
````
sudo logger -t test TESTFROMWEB01TOLOG01
````
**This is what you should get when it is successful:**

![image](https://github.com/user-attachments/assets/2d3583f1-fc8f-4268-a0de-d52653dd823b)

### Time Standardization Config on Various Op. Systems:

* Rw01-kerry = A form of Xubuntu Linux where time and date settings can be configured within the RSYSLOG.conf file. This is accessed by performing the command:
````
sudo nano /etc/rsyslog.conf
````
This is what should be shown:

![{C0E0D6FE-7CAB-438E-8A61-EA0CE198173D}](https://github.com/user-attachments/assets/d90ab413-0ab3-4715-8e57-72f91f83880d)

You then want to enable high precision timestamps, in order to do so you must comment out the following line:

````
#$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
````

Then you must restart rsyslog in order for the changes to take place.

* Web01-kerry = A Centos7 based OS, similar commands are run on here as it was through Xubuntu.

````
sudo nano /etc/rsyslog.conf
````

This is what will be shown after entering the file:

![{B1FEBB66-4EBA-4EE7-A2B9-E5EAD68663A1}](https://github.com/user-attachments/assets/f4091baf-277b-49e0-bb2b-ff049860e1af)

You must comment out the line to enable precision timestamps:

````
#module(load="builtin:omfile" Template="RSYSLOG_TraditionalFileFormat")
````

Then you must restart rsyslog in order for the changes to take place.

* Log01-kerry = Another Centos7 based OS, for this you must do exactly the same process as before:

````
sudo nano /etc/rsyslog.conf
````

This is what will be shown:

![{A40D5275-FDB6-417F-8AFC-A33AEE51BF52}](https://github.com/user-attachments/assets/500b066f-a825-4fa3-9781-836c0b03fbdf)

All you need to do is comment out the line below in order to enable high precision timestamps:

````
#$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
````

Restart rsyslog in order for the changes to take effect! 

