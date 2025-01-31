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

### Time Standardization Config:
