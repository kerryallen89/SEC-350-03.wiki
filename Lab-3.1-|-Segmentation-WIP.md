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

### Configure mgmt02

mgmt02 is a windows server, place this on your management segment (check your adapter in vcenter!)
* IP Address:  172.16.200.11
* Netmask:  255.255.255.240 (yes this is a /28)
* Gateway:  172.16.200.2
* DNS:  172.16.200.2

![image](https://github.com/user-attachments/assets/b3cf99c2-7caa-4306-91b6-f0afb0ac957a)

**Go to Lusrmgr.msc to add an administrative user**

![image](https://github.com/user-attachments/assets/6dcb8add-b2a8-469a-a3b5-c55f2e02a484)

**Go to Control Panel -> System and Security -> System to change hostname**

![image](https://github.com/user-attachments/assets/92f5a7ae-33b7-43d5-91de-3061ffc8d2ff)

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

![image](https://github.com/user-attachments/assets/5364994d-c036-4a23-8f37-8689a7232ef7)

**Deliverable 2:  You should also be able to get to your DMZ based web server from WKS01.  Provide a screenshot from WKS01 similar to the one below:**

![image](https://github.com/user-attachments/assets/450049bb-d531-4a28-bb8a-a70f3de2f406)

**Deliverable 3.  On mgmt02, provide a screenshot similar to the following one**

**Deliverable 4.  On Wazuh, provide a screenshot similar to the one below that shows your correct hostname, named administrative (sudo) user logged in and able to ping google.com and curl your web server.**

![image](https://github.com/user-attachments/assets/14d411b4-baa3-4cc8-a1e2-5b095fb6923c)

**Deliverable 5.  On mgmt1, provide a screenshot similar to the one below showing:**

* **ssh from mgmt1 on LAN to wazuh on MGMT**
* **another ping to google**
* **traceroute to champlain.edu with 4 hops**

![image](https://github.com/user-attachments/assets/00a48fb7-d998-4c9e-a25c-d0f2e998777c)

**Deliverable 6.  A screenshot similar to the one below that shows a ping from web01 to wazuh.**

![image](https://github.com/user-attachments/assets/8937b2ec-624e-493c-bd77-e8214e2cecdd)
