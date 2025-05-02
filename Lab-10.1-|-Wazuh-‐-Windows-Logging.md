## Install Active Directory Domain Services on mgmt02.

* Enter mgmt02 > Server Manager > Add Roles and Features > Role-Based or feature-based installation > mgmt02 selected > Active Directory Domain Services (ADDS) + Domain Name Server (DNS)

![image](https://github.com/user-attachments/assets/06eb22a2-337c-47df-8d6b-ddab64505c87)

## Installing Domain Services

**RUN AS ADMIN**

````
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

Install-ADDSForest -DomainName “kerry.local”

$pw = Read-Host -Prompt 'Enter a Password for this user' -AsSecureString 

New-ADUser -Name kerry-adm -AccountPassword $pw -Passwordneverexpires $true -Enabled $true

Add-ADGroupMember -Identity "Domain Admins" -Members kerry-adm

Install-WindowsFeature DNS -IncludeManagementTools

Add-DnsServerPrimaryZone -NetworkId “172.16.150.0/24” -ReplicationScope “Domain”

Add-DnsServerPrimaryZone -NetworkId “172.16.150.0/24” -ReplicationScope “Domain”
````

**MY DOMAIN NAME IS kerry.local**

### Open a large amount of tcp and udp ports between LAN and MGMT on the MGMT Firewall for a domain join to work.

### MGMT-to-LAN

````
set firewall name MGMT-to-LAN rule 30 action accept
set firewall name MGMT-to-LAN rule 30 description “allow ad service ports”
set firewall name MGMT-to-LAN rule 30 destination port “53,88,135,139,389,445,686,49152-65535,464,636,3268”
set firewall name MGMT-to-LAN rule 30 protocol “tcp_udp”
````
````
set firewall name MGMT-to-LAN rule 31 action accept
set firewall name MGMT-to-LAN rule 31 description "allow dns service ports" 
set firewall name MGMT-to-LAN rule 31 destination port "389,53,88,123,137,138,636"
set firewall name MGMT-to-LAN rule 31 protocol udp
````
### LAN-to-MGMT:
````
set firewall name LAN-to-MGMT rule 30 action accept
set firewall name LAN-to-MGMT rule 30 description "allow ad service ports"
set firewall name LAN-to-MGMT rule 30 destination port "88,135,53,88,135,139,389,445,686,49152-65535,464,636,3268”
set firewall name LAN-to-MGMT rule tcp
````
````
set firewall name LAN-to-MGMT rule 31 action accept
set firewall name LAN-to-MGMT rule 31 description "allow dns service ports" 
set firewall name LAN-to-MGMT rule 31 destination port "389,53,88,123,137,138,636"
set firewall name LAN-to-MGMT rule 31 protocol udp
````

## Joining wks1 to the new domain

I had to change my DNS a bunch for this to work but the shown below is what worked for me!

![{35B7DE15-EFBB-4BEF-AD41-C572CE414B67}](https://github.com/user-attachments/assets/55f4c614-510b-4d81-9cfb-6eb3ebbc2c08)

![{AC744566-F4B2-4A76-921C-B2F130DA4954}](https://github.com/user-attachments/assets/7db72022-a386-471e-bda7-4282afca5376)

![image](https://github.com/user-attachments/assets/faef204c-b025-4dfc-853c-cafd5e652bac)

Took a bit to figure this out, but finally got it!

## Installing Wazuh Agent on MGMT02 & WKS01

### MGMT02 Installation

![image](https://github.com/user-attachments/assets/7d19e78a-1524-47d4-9954-58b93c0255a2)

![image](https://github.com/user-attachments/assets/9817524f-d823-42c9-97c7-cadd8182a5f7)

![image](https://github.com/user-attachments/assets/a957162b-1dbd-49ac-9379-80f6d75fd376)

### WKS01 Installation

![image](https://github.com/user-attachments/assets/7177358d-1e63-4e18-a77b-3e2138daacca)

![image](https://github.com/user-attachments/assets/07bc4ed4-1b7d-4fe8-9eb7-8e51d90339ac)

### Adding MGMT02 & WKS01 to Windows Group

![image](https://github.com/user-attachments/assets/35f50378-a0f8-4f3a-a933-e427c7369b46)
 
# Deliverables

### Deliverable 1.  Install Active Directory Domain Services on mgmt02. Join wks1 to your new domain. Provide a screenshot showing a whoami and an ipconfig /all on wsk1 that indicates you are logged in as a domain user yourname-user@yourdomain.local

![image](https://github.com/user-attachments/assets/113524ea-e700-4c5d-b526-c831235cb6d9)

### Deliverable 2.  Figure out how to install Wazuh agents on wks1 and mgmt02, remember MGMT does not enjoy the same internet connectivity as LAN.  Provide a screenshot similar to the one below that shows these agents are registered with Wazuh.  Make sure to create a new Agent Group called windows.

![image](https://github.com/user-attachments/assets/53ae4b43-1a16-4315-b999-fda66e60e284)

### Deliverable 3. Login to yourname@yourdomain on wks1. This should be a valid connection.  You should be able find the workstation login event within the events for the wks1 agent.

![image](https://github.com/user-attachments/assets/ef57f2f9-57fc-49e5-8773-1812bff8fcfa)

### Deliverable 4.  Login to eviluser@yourdomain on wks1.  This should fail.  Find the event where data.win.eventdata.targetUserName=eviluser

![image](https://github.com/user-attachments/assets/5e52039b-0212-4ebd-b3da-d23da78182eb)

### Deliverable 5.  RDP from wks1 to mgmt02 using your valid domain administrator credentials.  Find the event that shows that connection.

Enable Remote Desktop Connection on Wks01

Pull up Remote Desktop and the following:

* **kerry.local\kerry-adm**

![image](https://github.com/user-attachments/assets/8054a207-61ed-4f3f-8ae6-3af8a2d786dc)

### Deliverable 6.  Do RDP test again but use incorrect credentials.  Make sure to show that this was a remote login attempt to include the source address or hostname

![image](https://github.com/user-attachments/assets/4f8e1e36-346e-4411-a5f8-d16c37f38022)

![image](https://github.com/user-attachments/assets/8b099730-b739-4076-b95b-7f583e95f466)

### Deliverable 7.  Provide a link to a technical journal entry that describes: 
* the changes required to your firewall or your dhcp server to allow wks1 to become a member of your domain.

   * Had to do the standard changes to the firewall, such as allowing more ports to be open and adding rules to allow for wks01 and mgmt02 to talk to each other.

* any issues you overcame, like getting the wazuh agent installer copied over to mgmt02.

   * I didn't really have issues with this part, I'm not gonna to lie. This was the only time Wazuh was ever nice to me, and I wish it really didn't happen on the last lab.


