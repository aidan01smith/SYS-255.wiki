THIS LAB WAS WEIRD BUT OK!!!

# Setting Up SSH

the first thing that we want to do for this is `ssh` into the dhcp box from the AD box. The best way to do this is through the command `ssh aidan@dhcp01-aidan` in powershell. After, you need to login and then you are in your linux box. 

_as a reminder, you can also use the application Putty on a windows machine for a more streamlined ssh experience :)_

# Installing And Configuring DHCP Services


Installing
-

Now, we have to install the dhcp services by using the command:

`sudo yum install dhcp` 

- if this doesn't work, it might already be installed and can be checked through the command:

`dhcp --version`

This package doesn't have everything we need for our dhcp to work and we will need to install dhcp-server as well.

`sudo yum install dhcp-server`


Configuring 
-

Elevate your privileges using `sudo -i` so we can edit the config files easier. Make and edit the config file by entering

`vi /etc/dhcp/dhcpd.conf`

and be sure to enter in the following:

![image](https://github.com/user-attachments/assets/4194ead2-9ef9-4877-9659-e40f44d55683)


- _note that the domain name will be the one you made before and NOT hermione.local_


This is the most annoying part because there isn't an explanation as to why this happens, but the actual dhcpd.service file is going to be located in `/lib/systemd/system` as opposed to the actual dhcp directory `/etc/dhcp`

You NEED to move and/or copy these dhcpd.service files over to the dhcp `/etc/` directory by doing:

`cp /lib/systemd/system/dhcpd.service /etc/dhcp && cp /lib/systemd/system/dhcpd6.service /etc/dhcp`

After you make sure your service file is in the right directory, then you can start the dhcpd service.

`systemctl start dhcpd`

and make sure that everything is running smoothly

`systemctl status dhcpd`

We will need to start dhcpd on boot as well which just means we have to input the line

`systemctl enable dhcpd` (this will make it run as soon as the box is turned on which will let us connect our workstation to the internet automatically)

# Configuring The Firewall

The default configuration on Rocky is to enable the firewall and allow both ICMP and SSH requests in.  The DHCP server will not work until we enable the firewall.  We will be using firewalld and the firewall-cmd utility to make this happen.

We can use the `firewall-cmd --list-all` command to see the current services running on it.

![image](https://github.com/user-attachments/assets/1caa8548-ee4a-47dd-ad89-0b73156e2462)

We will need to add the ports associated with dhcp as well in order to make the process as streamlined as possible.

![image](https://github.com/user-attachments/assets/c7100f4a-b429-49be-9c1c-1e76735e0ad1)


Once you are done with these configurations, you can exit the dhcp box (leave it turned on tho) and swap over to WKS01 to get it onto dhcp.

# Making The Workstations Connect Via DHCP

As a privileged user, you will now re-configure networking on WKS01 to use dynamic addressing rather than static addresses.


![image](https://github.com/user-attachments/assets/787c1413-f12a-4b70-abbf-b4206d157228)


And after this, everything should be configured and ready to go with DHCP!


# Problems I Had With This Lab

I didn't really face any problems with this lab other than moving the dhcpd.service file over to the directory that runs the file for dhcpd. It is instructed to do so previously in this lab journal, so if I read what I wrote, it should be all ok.
