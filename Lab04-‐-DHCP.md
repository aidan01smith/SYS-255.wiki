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

`vi /etc/dhcp/dhcp.conf`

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

