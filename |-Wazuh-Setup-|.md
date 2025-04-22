## Wazuh!

### Description of Wazuh: 

💡You've seen what a centralized syslog server can do in terms of receipt and organization of log files from across the enterprise.  In this new lab, we are going to experiment with a far more modern logging system called Wazuh.  Wazuh is one of several ELK based SIEMs.  We are using this one because of the relatively ease of installation as well as functionality.  Unlike a traditionally syslog client and server, Wazuh allows us to install agents on supported systems.  Agents can refine that information sent to their SIEM for streamlined analysis.

### How to Install a Wazuh node on our Wazuh Server:

**We are going to install our Wazuh node on our Wazuh Box (Jump) using the following command, which will download all the necessary packets and run the processes needed:**

````
curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i
````
### How to Install a Wazuh Agent:

**These series of screenshots will show a simple way to install a Wazuh Agent onto one of your boxes! Note, this is a post Midterm configuration, but the instructions still apply so PROCEED WITH CAUTION!**

![image](https://github.com/user-attachments/assets/7a921e16-2dbb-476d-9d2e-bd94f8d37fa7)

**On the main page of our Wazuh Dashboard, we want to click the drop-down button next to the Wazuh logo and click on "Agents", this will allow us to access our agents!**

![image](https://github.com/user-attachments/assets/845478d9-68fa-4312-a374-6dc4674f107e)

**Once we have accessed our Agents page, this will be blank for you (mine was already configured before completing these screenshots) but all you need to do is click on "Deploy New Agent"**

![image](https://github.com/user-attachments/assets/8dd88f29-c187-4b0e-863b-6738483aec73)

**Then choose the Operating System of the box you are installing the Agent on! For the example I am going to provide below, it will be of a Debian / Ubuntu system on an x86_64 architecture. If you are installing it to CentOS 7, then click on Red Hat / CentOS**

![image](https://github.com/user-attachments/assets/2b9b03ad-771b-4422-b740-4519f473342b)

**This is the example I am going to continue with, please change the settings to desired OS as the steps still apply to it!**

![image](https://github.com/user-attachments/assets/ea10bc23-d5d0-4c8e-b879-340f16fa433a)

**Now for the crucial part! The Wazuh Server address is NOT the address of the box you are putting the agent on! I've done it before in the past and it screws things up, so remember the address in the URL of your Wazuh Dashboard is your SERVER ADDRESS and to ONLY be used! So for me my Wazuh Server Address would be 172.16.50.4 and the group I will be applying it to is the Linux group. This group can be made me made with the instructions below!**

![image](https://github.com/user-attachments/assets/0128c33e-e38c-4f83-8c33-e6121684a535)

**Next is the crucial part, which is installing the Agent onto the box. MAKE SURE YOUR BOX CAN CONNECT TO THE INTERNET, OTHERWISE IT WON'T INSTALL! This is crucial as you are curling from the Wazuh Agent Package from the internet. Once you enter the command into the desired box's command line, say yes to its confirmation to download and then move onto the next step!**

![image](https://github.com/user-attachments/assets/7ea8c96b-30c2-4275-96c5-87e2b24d51f4)

**The final step is to reload the Wazuh Agent's daemon, and enable and start the newly created Wazuh Agent. This can be done with the commands shown above:**

![image](https://github.com/user-attachments/assets/bbcfe811-ea05-44d9-8035-01ee45e0da6b)

**Once done, your newly created Agent should appear inside your dashboard receiving traffic from the box it was downloaded on!**

### How to Create a Group:

**These instructions are to create a Group within Wazuh to better organize your Agents. Whilst not necessary, it's good practice to have when you need to manage a TON of Agents in one Manager.**

![image](https://github.com/user-attachments/assets/8670c9ee-32c9-45c5-abfb-a64f109ece89)

**First, you want to go to the drop-down beside the Wazuh logo and then click on "Management" which will open up the window to the right of it. Then click on "Groups" under "Administration".**

![image](https://github.com/user-attachments/assets/45356602-cc38-4082-8a10-08901d4b50d1)

**Then click on "Add new group" in the new page**

![image](https://github.com/user-attachments/assets/f4e5bc7e-df3c-4619-b7c2-1c55998f6041)

**Finally, type in whatever you want to name your newly created Group, for mine I chose "linux" as this will show the agents that are on Linux boxes.**

### Troubleshooting (IF NEEDED):

**Occassionally Wazuh didn't want to work and when accessing it via the webpage it doesn't always load, try the commands below as usually one of them isn't started. This was the only issue I had with the initial installation of Wazuh on Jump:**

````
sudo systemctl start wazuh-manager
sudo systemctl start wazuh-dashboard
sudo systemctl start wazuh-indexer
````

