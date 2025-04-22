## Wazuh!

You've seen what a centralized syslog server can do in terms of receipt and organization of log files from across the enterprise.  In this new lab, we are going to experiment with a far more modern logging system called Wazuh.  Wazuh is one of several ELK based SIEMs.  We are using this one because of the relatively ease of installation as well as functionality.  Unlike a traditionally syslog client and server, Wazuh allows us to install agents on supported systems.  Agents can refine that information sent to their SIEM for streamlined analysis.

## Deliverables

**Deliverable 1: A screenshot that clearly shows your wazuh server as accessed via mgmt01 similar to the one below**

![image](https://github.com/user-attachments/assets/f30cf254-92ad-49a8-81c6-d5c6f3772f03)

**Deliverable 2: Provide a wazuh screenshot that shows the registered agent on web01**

![image](https://github.com/user-attachments/assets/e96731b5-3398-40e2-b58c-559e33add44e)

**Same screenshot above shows valid connection to Web01**

**Deliverable 3: Attempt an ssh login using an invalid user on web01 similar to the screenshot below.  Search web01's wazuh security events until you find the associated event.**

![image](https://github.com/user-attachments/assets/f3ecbe34-d653-41ae-96d6-04d31a981ce0)

**Deliverable 4: Create a wazuh article in your tech journal.  Cover the installation of the server, including agent installation.  Find out where the agent files are located and peruse that directory structure.**

[How to Install Wazuh + Agents GitHub Page](https://github.com/kerryallen89/SEC-350-03/wiki/%7C-Wazuh-Setup-%7C)