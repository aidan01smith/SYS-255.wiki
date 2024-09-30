This assignment isn't too hard, just a bit weird because of what is asked and the video doesn't show much. We want to make different sectors in our dhcp box where we delegate different users to different read/write perms on the files in a directory. In this assignment, we used Fed, Bob, and Alice.


The Bulk of The Lab
-

Here are the commands to finish the lab:


We want to 

1. Create a new user named Fred
2. Create two new groups: Marketing and Management
3. Add Bob and Fred to the Marketing group
4. Add Alice to the Management group

```
sudo useradd Fred
sudo groupadd Marketing
sudo groupadd Management
sudo usermod -aG Marketing Bob
sudo usermod -aG Marketing Fred
sudo usermod -aG Management Alice
```

Then, create the required directories:

``` 
sudo mkdir /home/marketing
sudo mkdir /home/management
```

After this, we just need to make the necessary files and assign users to them using chmod and chown:

```
sudo touch /marketing/newproducts.txt
sudo chown :Marketing /marketing/newproducts.txt
sudo chmod 660 /marketing/newproducts.txt
sudo setfacl -m u:Bob:r-- /marketing/newproducts.txt
sudo setfacl -m u:Fred:rw- /marketing/newproducts.txt
```


and for the management directory:

```
sudo touch /management/bobreview.txt
sudo chown Alice:Management /management/bobreview.txt
sudo chmod 660 /management/bobreview.txt
```

Assigning Accounts to The Files
-

You will probably notice that when we use ls -ld or ls -l, the names of the accounts we just created don't show up. We need to make some of the accounts owners in order to actually display them properly.

Here's what we need to do:
______________________________________________________________________________________________________________________________________________

1. Change the ownership of the /home/management directory to Bob:

`sudo chown Bob:Management /home/management`

2. Add Fred to the Management group:

`sudo usermod -aG Management Fred`

3. Set the appropriate permissions on the directory:

`sudo chmod 770 /home/management`

4. To ensure that new files created in this directory inherit the group ownership, set the SGID bit:

`sudo chmod g+s /home/management`

______________________________________________________________________________________________________________________________________________
and everything should work after this :)


