# Week 7 - Lab06 - POST ASSESSMENT

For this lab, we are going to set up a new machine: FS01-aidan (that is my name) which is the windows file server that was newly implemented in out vcenter environment. It will be added to our AD as a new server.

# Setting Up Server Core

Configure Hostname and IP Address:

- Open the command prompt on FS01 and use sconfig to set up your server.
- Choose Option 1 to change the Domain to the one you configured (mine would be aidan.local)
- Hostname: Set to FS01-firstname using Option 2 in sconfig.
- IP Address:
    - Choose Option 8 in sconfig to configure network settings.
    - Set a static IP: 10.0.5.8 (ensure it matches your network configuration).
    - Assign appropriate gateway and DNS server addresses.

![image](https://github.com/user-attachments/assets/b5951ea2-9c3a-459e-990b-7c3a712993e1)

> the end result should look something like this ^^

After joining the domain, you can login as the "-adm" user by hitting ESC and signing in to said account. If this does not work, look for typos as those are the biggest fault doing this lab


***

# Joining FS01 in active directory

We want to see the configure the server in the active directory box so it is properly in the domain. THIS IS REALLY IMPORTANT!!!

Implementing and Using RSAT in AD
-

According to the lab: On AD02, within the Remote Server Administration Tools (RSAT) Feature adds File Service Tools and File Server Resource Manager Tools. 

We will be adding the feature using the "Add Roles and Features" Wizard located in the *Manage* menu in Windows Server Manger.

