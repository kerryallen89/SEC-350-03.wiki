**Note: This was completed after the Midterm Assessment**

## Port Forwarding

We've worked with NAT source rules when dealing with traffic from inside the network going out to the WAN.  Now we are going to add a NAT destination rule (a.k.a. port forwarding) so that any port 80 traffic coming to our firewall's WAN/eth0 interface will be forwarded on to web01. 
* The destination port refers to the port received by eth0 on fw1
* The inbound interface is eth0/WAN
* The address received is "translated" and forwarded to web01 port 80


![{2BA52AB9-98BE-4C9C-9295-471874794996}](https://github.com/user-attachments/assets/4fa7cbfa-a83c-42d0-8320-d652f93ed328)

To set this up, follow commands below:

````
set nat destination rule 8 description 'HTTP to Nginx'
set nat destination rule 8 destination port 80
set nat destination rule 8 inbound-interface eth0
set nat destination rule 8 protocol tcp
set nat destination rule 8 translation address 172.16.50.3
set nat destination rule 8 translation port 80
commit
save
````

### NAT destination rule on edge02, which allows for SSH traffic to jump through edge02's WAN address
![{26C9648C-440F-4ADF-BFC7-9482F137B61E}](https://github.com/user-attachments/assets/8cd2512c-c630-4938-8e11-0c228170874c)

![{8505446D-48E5-4F89-BF50-E5F278DB099A}](https://github.com/user-attachments/assets/65820c4a-b493-4325-a31f-b023bbd294a9)

To set this up, follow commands below:

````
set firewall name WAN-to-DMZ rule 2 action accept
set firewall name WAN-to-DMZ rule 2 description "SSH Cpabilities"
set firewall name WAN-to-DMZ rule 2 destination address 172.16.50.4
set firewall name WAN-to-DMZ rule 2 destination port 22
set firewall name WAN-to-DMZ rule 2 protocol tcp
set nat destination rule 2 description 'SSH to Jump'
set nat destination rule 2 destination port 22
set nat destination rule 2 inbound-interface eth0
set nat destination rule 2 protocol tcp
set nat destination rule 2 translation address 172.16.50.4
set nat destination rule 2 translation port 22
commit
save
````

## Setting Up Passwordless SSH

On jump I ran the following commands:
````
---for my default user (this was made before assessment)---
sudo useradd kerry
sudo usermod -aG sudo kerry
sudo passwrd kerry

---new user for this lab---
sudo useradd kerry-jump
sudo mkdir /home/kerry-jump/.ssh
sudo passwd kerry-jump

---ran into issue with blank user and hostname on login into kerry-jump---
sudo chsh -s /bin/bash kerry-jump
exit
then log back in to kerry-jump
````

On traveler, I ran the following commands into PowerShell:

````
ssh-keygen -f .\.ssh\jump-kerry
type C:\Users\kerry.allen-adm\.ssh\jump-kerry.pub | ssh kerry@10.0.17.148 "cat >> key"

# Note: for the command above to work, I had to delete the previous entry inside 
# the allowed hosts file in .ssh on Traveler

ssh kerry@10.0.17.148
sudo -i
cat /home/kerry/key >> /home/kerry-jump/.ssh/authorized_keys
chown -R kerry-jump:kerry-jump /home/kerry-jump/.ssh
chmod 600 /home/kerry-jump/.ssh/authorized_keys
chmod 700 /home/kerry-jump/.ssh/
sudo passwd -d kerry-jump
````

### Proof ssh works + Port Forward TCP/22 -> Jump**

![{E817171C-864D-4252-89A4-A802A9CD1B7C}](https://github.com/user-attachments/assets/abb40a7a-40f1-4940-8bd1-eadca0f8e77d)

**Create an account for the internal admin**

So the external user gets into jump using an ssh key, you will still want to manage jump via SSH from mgmt01.  Make sure you have a named administrative user so you can login as something other than champuser.  When you are done you should have a remote unprivileged passwordless user called yourname-jump, a privileged (sudo) user called yourname.  You can check your work with something like:

![{52EC2D42-FA70-46C1-BCC2-D6292CBFEA26}](https://github.com/user-attachments/assets/915382f0-51ef-4930-8d9d-4d273fd67e34)

### Wazuh agent on Jump
