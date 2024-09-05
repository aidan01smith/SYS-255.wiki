# Setting Up The Boxes


I messed up a lot, but I figured everything out and actually got it because of a dumb error, so here are all the steps I took to complete this lab:

We will be using a Windows box - wks01 as well as a Pfsense box - fw01

All the resources that I needed to complete this lab were in Vcenter which contained the VMs needed as well as the configuration menus. 

In the settings menu (accessed through clicking the actions link close to the top right part of the screen), we must cable the boxes together in order to achieve an internet connection in both of them. 

To do this, simply add a network adapter to fw01 by using the "add new device" button in the Virtual Hardware settings menu, and set the second network adapter to the student specific LAN (keep WAN as the first network adapter). After that, change the network adapter for wks01 to the same LAN that is used for the second one in fw01. This should cable everything together and allow the boxes to connect to the network. 

# Configuring the Boxes


fw01 Config
-

Power on the VMs and enter fw01 as we are going to configure it first. Login using the default passwords that are assigned (or reset the passwords) and navigate to the basic functions screen. Assign the interfaces first, so press 1 and hit enter to perform that action. Do not configure a VLAN, assign the WAN to em0 and the LAN to em1 by following the on screen prompts. 


1: __WAN Configuration__

After this, we must set an interface IP address. Enter 2 for the "Set Interface(s) IP address" function. Enter 1 to pick the WAN interface. All we want to configure is the IPv4 address, so do not say yes to DHCP, IPv6, or reverting back to HTTP (we want to stay on https). You are using a 24 bit subnet mask and for the WAN, we must set an upstream gateway which is assigned to us. 


2: __LAN Configuration__

We must set the LAN IP (MAKE SURE YOU HAVE THE CORRECT LAN IP - THIS STEP MADE ME HAVE TO RESTART THIS LAB THREE TIMES). To do this, go back to the set interface(s) IP address menu and now select 2 for the LAN interface. Keep all of the other settings that we used for the WAN, but use the IP that will connect yourself to the network (this could be whichever IP you need, for this lab we were all assigned our own IPs for the network). 



wks01 Config
-

Enter your Windows box and navigate to "**This PC**" in file explorer. Right-click on it and select **properties**. Click on **Change settings**, then the menu link labeled "**Change...**" to rename the computer. Rename the system to whatever is appropriate. After this, make an admin account. 

To do this, you can use the **run **function in Windows by inputting ```Windows-key + R``` and from there, type in "**lusrmgr.msc**". 

Double click the Users folder, then right-click on an empty space in the menu and select "New User". Type in your username, full name, a possible description, and a password. Make sure to uncheck the top box labeled "User must change password at next logon" and select "Password never expires". After that, click **Create**.

Now you are going to add you user to the administrator group by selecting the user, going to the "**Member Of**" menu, and selecting "**Add...**". Then, in the "Enter the object names to select (examples):" input box, type in the name that is displayed in "From this location" \Administrators (example: <WKS01-BOB\Administrators>). Log out and back in to confirm that this worked. 

wks01 IP Config
-

Navigate to the menu to change your IP in Windows (it is very weird and dumb how this is hidden).

1. Go to settings
2. Select **Network and Internet** then **Ethernet**
3. Select **Change adapter options**
4. Right-click **Ethernet0** (or whichever network option you're using) and select **properties**
5. Click on **Internet Protocol Version 4** and select **properties** again
6. Now you can change your IP, subnet mask, and default gateway


# Pfsense GUI Configuration

Go to browser and enter the LAN IP in the search bar - This should bring you to the pfsense config GUI. enter the default admin login and go through the set up wizard. 

For the wizard, enter:

1. hostname: fw1-yourhostname
2. domain: yourname.local
3. primary DNS: 8.8.8.8
4. secondary DNS: 1.1.1.1
5. on the Configure WAN Interface, uncheck the "Block private networks from entering via WAN" box at the bottom of the screen.
6. Set a root password.

then select "Finish"

Everything should work after this. I recommend restarting everything with these configs for everything to have a fresh connect. 


# Problems I Had With This Lab

The biggest problem that I had with this lab was not paying attention to the fact that I had my own IP assigned to me for my WAN. I couldn't connect my boxes to the network for a day, but I eventually actually looked in Canvas and figured out what I was doing wrong. Other than this, I really didn't run into any bumps, things were just slow (and so am I).

 


