## Routing and DMZ Lab

### **Configuring rw01-kerry**

![{0764691E-8FDA-4C3D-BEEE-32C1D20C5944}](https://github.com/user-attachments/assets/ad7f4b51-8260-40a0-98cd-04bf3ebb9ce6)

**This screenshot shows how to I successfully configured my rw01-kerry VM**
> I changed my default password to my own by using the **_passwd_** command

> I then added a user named **__kerry__** with the default information

> After that, I added the new user I created to the group **__wheel__** by using the command **__sudo usermod -aG sudo kerry__**

![{F4868F43-B203-4181-BC08-3933630E559F}](https://github.com/user-attachments/assets/8fd3db11-2698-440e-9198-3d92e6b41884)

I then set the hostname for rw01-kerry
> I did this by setting it to **__rw01-kerry.allen__** by using the command **sudo hostnamectl set-hostname rw01-kerry.allen**

**After that I used the commmand __nmtui__  and configured my Default address, gateway, and DNS**

**Deliverable 1:  Using rw01's web browser, go to champlain.edu.  Take a screenshot that shows your vsphere console name and your browser window similar to the following screenshot.**

![{7BC13C67-0D3E-44D3-B408-9043C0209A4B}](https://github.com/user-attachments/assets/7a7586f1-eff2-4cd4-99cd-ef680112bc67)

![image](https://github.com/user-attachments/assets/fbb4def1-214c-4188-99ce-f7f18f219159)


removed hashtags to uncomment these two statements:

![image](https://github.com/user-attachments/assets/bd59c4a0-b902-4f86-b960-9380788b24c3)

I then confirmed that rsyslog was listening to port 514. 

