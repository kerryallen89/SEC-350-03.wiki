## Edge02 Vyos configs

### Configure commands edge02

**IMPORTANT BEFORE SETTING UP EDGE02**

* Make sure before setting up box, go into to network setting and order network adapters like so:

![image](https://github.com/user-attachments/assets/58e997cd-5ea8-4960-bb49-cd42461f552a)

````
set system host-name edge02-kerry
set system name-server 10.0.17.2
set interfaces ethernet eth0 address 10.0.17.148/24
set interfaces ethernet eth0 description Kerry-WAN
set interfaces ethernet eht1 address 172.16.50.2/29
set interfaces ethernet eth1 description Kerry-DMZ
set interfaces ethernet eth2 address 172.16.150.2/24
set interfaces ethernet eth2 description Kerry-LAN
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
commit
save
````
### Internet access to zones:

**DMZ**

````
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit
save
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
commit
save
````

**LAN**
````
set nat source rule 20 outbound-interface eth0
set nat source rule 20 source address 172.16.150.0/24
set nat source rule 20 translation address masquerade
commit
save
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.150.0/24
commit
save
````
**MGMT**
````
set nat source rule 30 outbound-interface eth0
set nat source rule 30 source address 172.16.200.0/28
set nat source rule 30 translation address masquerade
commit
save
````
### Firewall Segmentation:
````
set zone-policy zone WAN interface 'eth0'
set zone-policy zone DMZ interface 'eth1'
set zone-policy zone LAN interface 'eth2'
set zone-policy zone WAN from DMZ firewall name 'DMZ-to-WAN'
set zone-policy zone WAN from LAN firewall name 'LAN-to-WAN'
set zone-policy zone DMZ from LAN firewall name 'LAN-to-DMZ'
set zone-policy zone DMZ from WAN firewall name 'WAN-to-DMZ'
set zone-policy zone LAN from DMZ firewall name 'DMZ-to-LAN'
set zone-policy zone LAN from WAN firewall name 'WAN-to-LAN'
commit
save
````
### Rule 1:
**DMZ-to-LAN**
````
set firewall name DMZ-to-LAN default-action 'drop'
set firewall name DMZ-to-LAN enable-default-log
set firewall name DMZ-to-LAN rule 1 action 'accept'
set firewall name DMZ-to-LAN rule 1 state established 'enable'
commit
save
````

**DMZ-to-WAN**
````
set firewall name DMZ-to-WAN default-action 'drop'
set firewall name DMZ-to-WAN enable-default-log
set firewall name DMZ-to-WAN rule 1 action 'accept'
set firewall name DMZ-to-WAN rule 1 state established 'enable'
commit
save
````

**LAN-to-DMZ***
````
set firewall name LAN-to-DMZ default-action 'drop'
set firewall name LAN-to-DMZ enable-default-log
set firewall name LAN-to-DMZ rule 1 action 'accept'
set firewall name LAN-to-DMZ rule 1 state established 'enable'
commit
save
````

**LAN-to-WAN**
````
set firewall name LAN-to-WAN default-action 'drop'
set firewall name LAN-to-WAN enable-default-log
set firewall name LAN-to-WAN rule 1 action 'accept'
set firewall name LAN-to-WAN rule 1 state established 'enable'
commit
save
````

**WAN-to-LAN**
````
set firewall name WAN-to-LAN default-action 'drop'
set firewall name WAN-to-LAN enable-default-log
set firewall name WAN-to-LAN rule 1 action 'accept'
set firewall name WAN-to-LAN rule 1 state established 'enable'
commit
save
````

**WAN-to-DMZ**
````
set firewall name WAN-to-DMZ default-action 'drop'
set firewall name WAN-to-DMZ enable-default-log
set firewall name WAN-to-DMZ rule 1 action 'accept'
set firewall name WAN-to-DMZ rule 1 state established 'enable'
commit
save
````


