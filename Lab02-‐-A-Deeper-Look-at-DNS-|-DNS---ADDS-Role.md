# Configuring DNS in ad01

We are going to assign a Windows server to our DNS so we don't need to manually associate IP addresses with hostnames.In Windows environments, you will often find that the DNS Server and a directory lookup service called Active Directory are combined on one platform. We will configure such a system on a Windows Server 2019 virtual machine that provides Domain Name and Active Directory Service for our own network.

# Making The Active Directory

First thing we have to do is to get the AD on the LAN. We then must change our IP to match our DNS IP (/24 CIDR) with the default gateway as the DNS' domain IP. These should be simple to do as they are explained in [[Lab01 ‐ Configurations]]. Next, we have to rename the computer as ad01-yourname and restart the computer when prompted.

Accessing Server Manager
-

Server Manager should already be an application in your computer's library. Open it and navigate to **Manage** in the top-right corner of the window. Click on **Add Roles and Features**. Click through the default settings until you reach the menu to add **Active Directory Domain Services**. Add that feature, and then finish the install process. 

After the install finishes, there should be an option for post deployment configuration which we should complete, so click on it. Make sure you select **Add a new forest** and have the root domain name be ```yourname.local``` and make a password. After this, click through the default settings and at the end select the "Restart..." on the last page of the wizard before install. Then hit install.

_Probably the most tedious part of this lab is just waiting for the AD to wait for the installation process to finish every time a task is completed._ 

After the restart process, you should have access to YOURNAME\Administrator, to which you can login with the previously made credentials. 

DNS Manager
-

Now we get to configure the actual communications between the boxes in our network. Open up server manager and wait for the tools to load in. Next, navigate to the "tools" menu and click on DNS. This will let you have access to the DNS manager.

 In he forward lookup zone, right click the folder, and then select **New Host (A or AAAA)** and create a pointer towards fw01. DO this by making ```fw01-yourname``` the name of the Host, and input the IP Address as the default gateway. Select the box to update the pointer and hit ok. THIS WILL GIVE YOU AN ERROR MESSAGE, which you should ignore and hit ok, and exit the window. 

Create a reverse lookup zone by right clicking the aptly named folder and select **New Zone**. After which, click through the default settings until you need to input a network ID, in which you put in the network ID of your network. 

After this, go back to the forward lookup zone folder, find your profiles and update the PRT record by selecting the profiles, unchecking the PTR record box, hit apply, re-select the box, and hit apply again (do this for both ad01 and fw01 profiles). 

Exit DNS Manager.

Adding User Profiles in Windows
-

Navigate to the AD DS menu in server manager, right-click your profile, and select **Active Directory Users and Computers**. Navigate to the **Users** folder and make a new user. Create an admin account with the full name being "yourname-adm" and the logon name being "your.name-admin" (remmeber the password you set up for this account as this is the domain admin account). Add this account to the "Domain Admins" group. Create another profile for a regular user with your name but this time, you don't add it to any group.

# Preparing the WKS01 Box

Once in the wks01 box, change the DNS IP to the IP of your ad01 box. Navigate to the computer renaming menu, and add the box to "yourname" domain to which you must input the domain admin profile in the window that pops up after you add the workstation to the domain. The computer will be a part of the domain now.

After this, you can login to the workstation box using the credentials created in the ad01 box using the @yourname domain in the login screen YAAAAAY!!!!!!!!


# Problems I Had With This Lab

I am going to be honest, I don't remember what I struggled with in this lab because my box didn't have persistence enabled on it and that was the main issue for so long. THANKS DEVOPS TEAM I LOVE YOU GUYS SO MUCH (I actually do please don't be mad at me Erik)



