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

### **Deliverable 1:  Using rw01's web browser, go to champlain.edu.  Take a screenshot that shows your vsphere console name and your browser window similar to the following screenshot.**

![{7BC13C67-0D3E-44D3-B408-9043C0209A4B}](https://github.com/user-attachments/assets/7a7586f1-eff2-4cd4-99cd-ef680112bc67)

### **Deliverable 2.  Successfully ping google.com and provide a screenshot similar to the one below.**

![image](https://github.com/user-attachments/assets/b3c5c6ee-b39d-4cda-8362-d43a0c9b5974)

### **Deliverable 3:  Provide a screenshot of a successful ping from web01 to 8.8.8.8 followed by a failed DNS lookup for google.com**

![image](https://github.com/user-attachments/assets/fb531e6c-288e-480a-a07d-534f798bb693)

### **Deliverable 4:  Submit a successful ping to google.com from web01, and make sure your hostname is correct as well.**

![image](https://github.com/user-attachments/assets/58735527-2856-417d-b63d-983c15a49918)

### **Deliverable 5:  Submit a screenshot of your ifconfig followed by a successful ping to google.com from log01**

![image](https://github.com/user-attachments/assets/4b52d90a-dec7-49fd-a165-11c6573f028f)

### **Deliverable 6:  Submit a screenshot showing rw01 successfully browsing the test page on your httpd server.**

![image](https://github.com/user-attachments/assets/f58329d9-e010-40b0-af0f-9db703774a39)

### **Deliverable 7:  Take a screenshot that shows the test message arriving in log01’s /var/log/messages file from web01.**

![image](https://github.com/user-attachments/assets/fd408ac3-a22f-4dbd-80af-3539c25eda03)

### **Deliverable 8:  Provide a screenshot that shows this layered ssh session.**\

![image](https://github.com/user-attachments/assets/02ae8684-fe04-436b-8ff5-52244d9a242d)


