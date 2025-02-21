### Setting up Mgmt01-kerry

![{E1B3697C-AB5E-48B1-8883-D53B4A95528C}](https://github.com/user-attachments/assets/ce14f515-33e3-46ad-8a36-dfc451240816)

* **IP Address: 172.16.150.10/24**
* **Gateway Address: 172.16.150.2**
* **DNS Server: 172.16.150.2**
* **Hostname: mgmt01-kerry**

![image](https://github.com/user-attachments/assets/a16f8846-3cb1-4ad7-99a3-214e303c492f)

![image](https://github.com/user-attachments/assets/3016e4ae-cc2c-4863-97cd-143f2e1a7bce)

Very similar to rw01 setup as both are Ubuntu boxes. These are the configs for mgmt01:

![image](https://github.com/user-attachments/assets/83f022d6-58dc-4fa0-846d-8fd512c6d6b4)

These are the new firewall rules, we can do this by ssh-ing onto our fw01 server!

![image](https://github.com/user-attachments/assets/7d74ac28-e584-45dc-b2d7-939792063815)

Now we can try pinging google.com!

![image](https://github.com/user-attachments/assets/bf6c7c09-f74f-41c6-bf58-28349768e602)

### Installing Chrome Remote Desktop on mgm101-kerry:

*  Sign into Google, then turn on sync
* Google "Chrome Remote Desktop"
* Set up via SSH
* Download the Linux file, then copy and paste the Linux command into the Terminal
* Create a 6-Digit pin 

![image](https://github.com/user-attachments/assets/b8e8a327-a4d3-4706-b09c-124eb8060f42)

Should look like this in Chrome Remote Desktop:

![image](https://github.com/user-attachments/assets/b3048718-19e7-43ae-93ba-3f4793bd77af)

> Ensure to logout before remoting in through CRD 💯 

Configure SSH Key Authentication on Mgmt01-kerry to log01-kerry:

* ssh-keygen
* ssh-copy-id kerry@172.16.50.5

![image](https://github.com/user-attachments/assets/a4601a58-b97a-4436-b252-6824a8b3beae)

### Log Organization on Log01:

Having all of our remote logs stuffed into log01's  /var/log/messages or /var/log/secure is not helpful. Remote logs should be segregated and ideally stored on reliable and redundant storage in a manner that supports dealing with discrete event types. We are going to store logs in a directory hierarchy in order to provide this organization.

We are going to back out our changes from Lab 1 to the main **/etc/rsyslog.conf** file on log01 and make a custom "drop-in" configuration file for sec350.  

The screenshot below shows the **comments (#)** being reapplied.

> sudo nano /etc/rsyslog.conf

![image](https://github.com/user-attachments/assets/ec0fb2cb-a2d8-4c2e-9504-8f35fc20e0ca)

### Custom rsyslog drop in file

Examine the following linked [03-sec350.conf](https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf) syslog configuration file

From your VMs (SEC-350-WAN), it can also be accessed from the SEC 350 web server: 
http://10.0.17.3/03-sec350.conf

Manually typing this file is no fun, If you have figured out how to achieve full on copy paste that is the way to go.  Alternatively a wget similar to below will save you some time. However, you can use wget http://10.0.17.3/03-sec350.conf

* sudo -i
* cd /etc/rsyslog.d/
* sudo wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf
* cat 03-sec350.conf

![image](https://github.com/user-attachments/assets/d1792501-63a7-43c1-854c-eb30f3973c34)

The config file should be saved to /etc/rsyslog.d

This configuration file (03-sec350.conf) will dynamically create and name files based upon hostname, date and process name. Input over udp 514 is associated with the RemoteDevice ruleset which in turn uses the dynamic template configuration called “DynFile”.

### Restart Rsyslog and Test

Restart the rsyslog service on log01(1), and repeat your tests from the first logging lab by using logger on web01 (2)

![image](https://github.com/user-attachments/assets/8ff9de18-d125-4a4b-b9aa-228af0ade426)

![image](https://github.com/user-attachments/assets/a219ee4d-d4ff-406f-9de4-57c686da8bd9)

### web01: Logging Authorization Events

Modify the rsyslog client configuration on web01 so that authentication events are forwarded to our log server.  (NOTE: check your Tech Journal for web01’s client config file) Make sure to restart the rsyslog service on web01.  

Reminder.  This config file entry goes on web01 not log01. 
(If you botch this you will set up a logging loop that will rather quickly fill up log01's hard drive.)

**ON WEB01-KERRY**

> sudo nano /etc/rsyslog.d/sec350-client.conf

![image](https://github.com/user-attachments/assets/1d4f0de4-1fd3-4edb-9818-32e9b40eb81e)

````
user.notice @172.16.50.5
authpriv.* @172.16.50.5
````
> sudo systemctl restart rsyslog

### rw01->ssh->web01

SSH into web01 from rw01, make sure you type the wrong password at least once, if you've enabled keybased authentication, passwords aren't really an issue so use an invalid user instead.

![image](https://github.com/user-attachments/assets/c267f494-a749-4eef-9145-91cabb563027)

![image](https://github.com/user-attachments/assets/707b9797-b8a3-4b65-bf04-37bc8a2a1ab7)

### fw01: Logging Authorization Events

We are going to adjust the vyos configuration to send authentication messages from fw01 to log01.  Note, vyos does produce a ton of useless authentication messages which we are going to have to deal with at some point.

Get in the habit of changing the default passwords, particularly on systems that are exposed to others.  Figure out how to do this on vyos.  You can also use ssh key-based authentication.

**To Enable Log Fowarding from fw01**

On Fw01-kerry:
* configure
* set system syslog host 172.16.50.5 facility authpriv level info
* commit
* save

![image](https://github.com/user-attachments/assets/eb08b744-0417-4f87-8631-15596cb230c8)

**Exit out of vyos repeatedly until you are forced to login again  you can do this over ssh or from the console. Login again. This should send fw01 authentication events to your log01 server. Make sure you make a mistake on one of the logins.**

On mgmt01:

![image](https://github.com/user-attachments/assets/346d85e2-e550-4142-bc9d-3573cb885f57)

### Installing Tree on Log01

This section of the lab requires us to set up a tree. This is an issue as we don't have it installed, but below is how we do this :)

Credit to [Gavin Francisco](https://github.com/GavinFrancisco/my-tech-journal/wiki/Lab-2.2---Syslog-Organization-on-log01) for how to create a backup and how to install tree on log01 effectively!

![image](https://github.com/user-attachments/assets/47f40c4b-3b3d-4dff-a1db-cdf77841a26a)

Code inside the file:

![image](https://github.com/user-attachments/assets/5443bbcb-f147-4938-9e8d-f1fe9e4487f1)

Then run `sudo yum clean all` and `sudo yum makecache` as this allows us to get the space necessary to install our tree. Then install tree by running the command:  `sudo yum install -y tree`. If done right, your tree should install!

Now that this is done, we now have to run an ssh command as a non-existent user on mgmt01-kerry to populate our logs 💯 

![image](https://github.com/user-attachments/assets/a7ef05a4-061e-43a9-b519-2e5bbce956c0)

Now if we run a `tree .` command, we should see it start working!

![image](https://github.com/user-attachments/assets/70c104a5-948e-4750-bbf4-6c867cd95de5)

Now, if we look into our log, we will see it showing the failed login attempts!

![image](https://github.com/user-attachments/assets/c9533f15-25ea-4556-81bd-3541f1873a77)


***
### Deliverables:

**Deliverable 1.  Using a chrome remote desktop session on mgmt01, ssh into your log01's named user account similar to the screenshot below. (Note, the session below uses ssh key authentication which you are welcome to configure).  Provide a screenshot that shows your CRD session as well as your SSH login.**

![image](https://github.com/user-attachments/assets/b261f888-eec3-45cd-8046-c6f9086fe0dd)

**Deliverable 2.  Provide a screenshot that shows steps 3 and 4 from above.**

![image](https://github.com/user-attachments/assets/8ff9de18-d125-4a4b-b9aa-228af0ade426)

![image](https://github.com/user-attachments/assets/a219ee4d-d4ff-406f-9de4-57c686da8bd9)

**Deliverable 3.  Login to log01 via mgmt01, Take a screenshot showing the failed login from your mgmt01 linux system.**

![image](https://github.com/user-attachments/assets/d4ad6237-9928-423f-93e6-298de98407c4)

**Deliverable 4.  Submit a screenshot showing the tree structure of log01 /var/log/remote-syslog directory as well as the contents of a failed login message from fw01. It should look like the following screenshot.  If tree is missing, install it.**

![image](https://github.com/user-attachments/assets/70c104a5-948e-4750-bbf4-6c867cd95de5)

![image](https://github.com/user-attachments/assets/3f569400-8739-41a3-b955-07f5d68aa925)
