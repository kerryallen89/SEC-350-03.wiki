## Step 1: Configure WKS01

This system will be a Windows 10 VM that represents a typical client in our internal LAN (SEC-350-LAN).  You should have set the LAN interface on FW1 last week.

Create a named user and add them to the local administrators group.  Change the hostname to wks01-yourname.  Reboot as necessary.

![image](https://github.com/user-attachments/assets/97eb8b08-3eb7-4dc6-bc7a-41fec85d9967)

**Create a New User**
* lusrmgr.msc
* User -> new user -> create

![image](https://github.com/user-attachments/assets/76a0bbb8-bfcc-4335-b147-b15e218167a9)

![image](https://github.com/user-attachments/assets/933cf5df-9879-43f4-a799-48c54ed47671)

> groups -> Administrators -> Add to Group... -> Add...

![image](https://github.com/user-attachments/assets/660ef586-a716-40b8-be4e-17a61ecacd31)

> Ok -> Apply

![image](https://github.com/user-attachments/assets/93ca337c-fb00-4c6c-b203-37361de40040)

**Network Config.**
* IP Address: 172.16.150.50
* Netmask: 255.255.255.0
* Gateway: 172.16.150.2
* DNS: 172.16.150.2

![image](https://github.com/user-attachments/assets/81004e7e-4541-4e4c-9a28-b85cf26f73c8)

**RESTART VM TO TAKE EFFECT**

## Update fw01 - LAN Configuration

## Deliverables

In week 1 you created a NAT source rule 10 for the DMZ.   In week 2, you created a new NAT source rule 20 for the LAN.  

In this lab, create a source rule 30 for NAT FROM MGMT to WAN. Refer to your previous lab or better yet, your tech journal for the correct vyOS syntax.

What you should do to configure for NAT and DNS Forwarding on fw01:

````
configure

set nat source rule description "NAT FROM MGMT to WAN"

set nat source rule 30 outbound-interface eth0

set nat source rule 30 source address 172.16.200.0/28

set nat source rule 30 translation address masquerade

commit

save

show nat source rule 30
````



**Deliverable 1:  Validate LAN access (you will test MGMT later) Provide a screenshot similar (change the IP address) to the one below.  From WKS01:**

* **show results of the whoami command**
* **hostname command**
* **ping champlain.edu**

**Deliverable 2:  You should also be able to get to your DMZ based web server from WKS01.  Provide a screenshot from WKS01 similar to the one below:**

**Deliverable 3.  On mgmt02, provide a screenshot similar to the following one**

**Deliverable 4.  On Wazuh, provide a screenshot similar to the one below that shows your correct hostname, named administrative (sudo) user logged in and able to ping google.com and curl your web server.**

**Deliverable 5.  On mgmt1, provide a screenshot similar to the one below showing:**

* **ssh from mgmt1 on LAN to wazuh on MGMT**
* **another ping to google**
* **traceroute to champlain.edu with 4 hops**

**Deliverable 6.  A screenshot similar to the one below that shows a ping from web01 to wazuh.**

**Deliverable 7.  export the firewall configurations at the end of week 3 for fw-mgmt and fw1.  The following command line will provide the most usable format.  Provide screenshots or links to your firewall configurations in github.**