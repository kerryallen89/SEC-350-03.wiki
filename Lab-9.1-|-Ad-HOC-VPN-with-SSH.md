### Add a firewall rule on edge02 to let rdp through:

````
set firewall name DMZ-to-LAN rule 7 action accept

set firewall name DMZ-to-LAN rule 7 description RDP

set firewall name DMZ-to-LAN rule 7 destination address 172.16.200.11

set firewall name DMZ-to-LAN rule 7 destination port 3389,13389

set firewall name DMZ-to-LAN rule 7 protocol tcp
````

![image](https://github.com/user-attachments/assets/771ddc24-6651-4e6e-a9ac-fb6b4ce824b4)


### Add a firewall rule on LAN-to-MGMT on fw-MGMT to allow rdp:

````
set firewall name LAN-to-MGMT rule 4 action accept

set firewall name LAN-to-MGMT rule 4 description rdp

set firewall name LAN-to-MGMT rule 4 destination port 3389

set firewall name LAN-to-MGMT rule 4 protocol tcp
````

![image](https://github.com/user-attachments/assets/1017b9c5-9428-4aa8-91a7-9d9efe257942)

### To open a tunnel on traveler, use the following command:

- WIP