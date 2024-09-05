Setting Up The Boxes
-

I messed up a lot, but I figured everything out and actually got it because of a dumb error, so here are all the steps I took to complete this lab:

We will be using a Windows box - wks01 as well as a Pfsense box - fw01

All the resources that I needed to complete this lab were in Vcenter which contained the VMs needed as well as the configuration menus. In the settings menu (accessed through clicking the actions link close to the top right part of the screen), we must cable the boxes together in order to achieve an internet connection in both of them. To do this, simply add a network adapter to fw01 by using the "add new device" button in the Virtual Hardware settings menu, and set the second network adapter to the student specific LAN (keep WAN as the first network adapter). After that, change the network adapter for wks01 to the same LAN that is used for the second one in fw01. This should cable everything together and allow the boxes to connect to the network. 

Configuring the Boxes
-

Power on the VMs and enter fw01 as we are going to configure it first. Login using the default passwords that are assigned (or reset the passwords) and navigate to the basic functions screen. Assign the interfaces first, so press 1 and hit enter to perform that action. Do not configure a VLAN, assign the WAN to em0 and the LAN to em1 by following the on screen prompts. 


1: __WAN Configuration__

After this, we must set an interface IP address. Enter 2 for the "Set Interface(s) IP address" function. Enter 1 to pick the WAN interface. All we want to configure is the IPv4 address, so do not say yes to DHCP, IPv6, or reverting back to HTTP (we want to stay on https). You are using a 24 bit subnet mask and for the WAN, we must set an upstream gateway which is assigned to us. 


2: __LAN Configuration__

We must set the LAN IP (MAKE SURE YOU HAVE THE CORRECT LAN IP - THIS STEP MADE ME HAVE TO RESTART THIS LAB THREE TIMES)


