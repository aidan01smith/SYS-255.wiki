# Making Our DHCP01 Box

FIRST thing that we must do is assign an IP to the DHCP box using ```nmtui```

NMTUI
-

This is a tool that is used to configure an IP to a Linux machine. First, you will be greeted with a menu to edit a connection. Select it and then the wifi device you are using (in this case it's ens192). Then follow this information:
![image](https://github.com/user-attachments/assets/27d89932-4e64-4d1a-9237-8556cbfa828b)


Next, we will set a hostname for the DHCP box in ```NMTUI``` by exiting out of the previous window and selecting the **set system hostname** option. Then, just simply enter the hostname (dhcp01-firstname) and hit hit ok. 

This whole process will add the DHCP box to our network and apply it to the DNS. The purpose of the DHCP box is to allow the workstation and other boxes to add themselves to the network automatically.

Adding a Privileged User
-

We are going to be adding a new user to the DHCP box so we aren't just constantly in root. to do this, use these commands:

```sudo useradd -m username```

```sudo passwd username```

```sudo usermod -aG wheel username```

To verify the existence of the user:

```id username```

# Remote Access From AD01

make sure you can ping the dhcp box from your AD through powershell. Next, we are going to ssh into the box using powershell by using the command:

```ssh firstname@dhcp01-firstname```

navigate to the parent directory (/) and use ```ls -l``` to figure out file permissions. Next, we are going to install "tree" using the **yum** package manager in centos. 

```sudo yum install -y tree```


And finally, show the groups of the users by using ```groups```. After this, you can exit ssh by literally typing exit or you can **poweroff** everything.



# Problems I Had With This Lab

I love linux so much this was a really nice and refreshing lab to just do. Configuring this box gave me no troubles other than forgetting to make a forward lookup zone in the DNS.