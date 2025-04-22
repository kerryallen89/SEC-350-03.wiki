**Note: This was completed after the Midterm Assessment**

### Current Network Config of Traveler02:

![{DB00C017-ECC8-445C-966B-09EE1FBD74E6}](https://github.com/user-attachments/assets/af74cdf5-c744-48cd-b78f-6d9372795341)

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
set firewall name WAN-to-DMZ rule 2 description "SSH Capabilities"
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

### Wazuh agent on Web

- This was changed from Jump to Web as Jump was turned into our Wazuh Manager, so I put this agent on an available box, which was Web.

**UNABLE TO PERFORM, CANNOT CONNECT TO INTERNET AFTER ASSESSMENT WITHOUT MESSING UP CURRENT SETUP**

Due to me unfortunately not being able to perform Curl on the site required in order to download the Agent onto Web01-kerry, I will at least show the steps and what it looks like when it successfully shows up (on my Nginx Agent).

![{D002AB64-CAFD-4095-95B8-4C8B4BF534C1}](https://github.com/user-attachments/assets/8ac5d6bb-4869-4a8d-aa29-36fffc1b359e)

Once you get a successful connection, you want to click "Deploy New Agent" in the Agents Tab. Then you want to fill out the following below, this depends on where you are installing the agent to. For the Wazuh Server Address, it is the address of your WAZUH MANAGER, not the address of your AGENT. So for mine it is **"172.16.50.4"** as shown in the url. 

![{94ABC23E-D253-4E2F-B508-51AEA67CB926}](https://github.com/user-attachments/assets/b87494c3-9459-49fb-91d8-28916092f3bf)

Then you want to assign the Agent to a group, this is made when you create your first agent. So for mine, I am adding it to the "linux" group, this is just for organizational purposes. Then the important part is shown at the bottom, which is the command to install the Agent onto the desired box. Unfortunately it won't work for me without breaking my Firewall's current configs.

![{D8568130-2A77-4190-9C2A-F0FEABA4748A}](https://github.com/user-attachments/assets/db0c20bd-3edc-4921-83d5-29668439249f)

After running the command above, you want to then run these three commands after it to successfully start the agent, which will show up in your dashboard.

![{9EBB2CCC-661E-45A5-A272-E4FD6169781F}](https://github.com/user-attachments/assets/2668cc3e-3260-4f3b-a654-66b3f9a706a5)

![{F7D2AC03-DB06-4AA4-8E52-0D30F2492E21}](https://github.com/user-attachments/assets/3e05d004-a046-4b37-be5f-2650c646dbb9)

### Reflection:

The only issue I had with this lab was Wazuh, as it was with previous labs and on the assessment. Due to this lab being done after the assessment, I wasn't able to do some parts due to how the boxes were in their current state. The one thing I will say that I didn't like is the inconsistencies we had with having to download the agent on Jump which is impossible as our Wazuh Manager is on Jump. I understand the reasoning behind it, but it gave unnecessary difficulties that could've been avoided if we had a dedicated Wazuh box.

### TROUBLESHOOTING:

I GOT WAZUH TO GET ON MY WEB01 VM. Had to mess with around with my firewall rules regarding DMZ to WAN and vice versa.

![image](https://github.com/user-attachments/assets/6ede605a-04ba-4623-a995-90713da5f7c6)

![image](https://github.com/user-attachments/assets/359d1289-0ccc-4842-bd05-305b23fe30e4)

