THIS LAB WAS WEIRD BUT OK!!!

# Setting Up SSH

the first thing that we want to do for this is `ssh` into the dhcp box from the AD box. The best way to do this is through the command `ssh aidan@dhcp01-aidan` in powershell. After, you need to login and then you are in your linux box. 

_as a reminder, you can also use the application Putty on a windows machine for a more streamlined ssh experience :)_

# Installing And Configuring DHCP Services

Now, we have to install the dhcp services by using the command:

`sudo yum install dhcp` 

- if this doesn't work, it might already be installed and can be checked through the command:

`dhcp --version`

This package doesn't have everything we need for our dhcp to work and we will need to install dhcp-server as well.

`sudo yum install dhcp-server`



