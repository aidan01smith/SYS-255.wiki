# Configuring DNS in ad01

We are going to assign a Windows server to our DNS so we don't need to manually associate IP addresses with hostnames.In Windows environments, you will often find that the DNS Server and a directory lookup service called Active Directory are combined on one platform. We will configure such a system on a Windows Server 2019 virtual machine that provides Domain Name and Active Directory Service for our own network.

# Making The Active Directory

First thing we have to do is to get the AD on the LAN. We then must change our IP to match our DNS IP (/24 CIDR) with the default gateway as the DNS' domain IP. These should be simple to do as they are explained in [[Lab01 ‐ Configurations]]. Next, we have to rename the computer as ad01-yourname and restart the computer when prompted.

Accessing Server Manager
-

Server Manager should already be an application in your computer's library. Open it and navigate to **Manage** in the top-right corner of the window. Click on **Add Roles and Features**. Click through the default settings 


Probably the most tedious part of this lab is just waiting for the AD to wait for the installation process to finish every time a task is completed. 



# Problems I Had With This Lab

I am going to be honest, I don't remember what I struggled with in this lab because my box didn't have persistence enabled on it and that was the main issue for so long. THANKS DEVOPS TEAM I LOVE YOU GUYS SO MUCH (I actually do please don't be mad at me Erik)



