# Week 7 - Lab06 - POST ASSESSMENT

For this lab, we are going to set up a new machine: FS01-aidan (that is my name) which is the windows file server that was newly implemented in out vcenter environment. It will be added to our AD as a new server.

# Setting Up Server Core

1. Configure Hostname and IP Address:

    - Open the command prompt on FS01 and use sconfig to set up your server.
    - Hostname: Set to FS01-firstname using Option 2 in sconfig.
    - IP Address:
        - Choose Option 8 in sconfig to configure network settings.
        - Set a static IP: 10.0.5.8 (ensure it matches your network configuration).
        - Assign appropriate gateway and DNS server addresses.
