**Note: This was completed after the Midterm Assessment**

### Port Forwarding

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

