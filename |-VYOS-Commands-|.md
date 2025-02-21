### Commands to set up Hostname:
````
configure

set system host-name fw01-kerry

commit

save
````

### Commands to set Interfaces:
````
configure

set interfaces ethernet eth0 description SEC350-WAN

set interfaces ethernet eth1 description SEC350-DMZ

set interfaces ethernet eth2 description SEC350-LAN

set interfaces ethernet eth0 address 10.0.17.148/24

set interfaces ethernet eth1 address 172.16.50.2/29

set interfaces ethernet eth2 address 172.16.150.2/24

commit

save
````

### How to set up Gateway and DNS:
````
configure

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2

set system name-server 10.0.17.2

commit

save
````

### How to set up NAT and DNS Forwarding:
````
configure

set nat source rule 10 description "NAT FROM DMZ TO WAN"

set nat source rule 10 out-bound-interface eth0

set nat source rule 10 source address 172.16.50.0/29

set nat source rule 10 translation address masquerade

commit

save
````
### How to Change Password for User:
````
configure

set system login user [username] authentication plaintext-password [new password]

commit

save

exit
````
