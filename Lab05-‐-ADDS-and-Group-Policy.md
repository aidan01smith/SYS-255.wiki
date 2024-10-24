# Creating The OU In AD

The First thing that we must do is create an OU for where our group policy is going to be housed. This allows us to create "child" OUs for organizational purposes including groups, computers, and users

Making The OU in Server Manager
-

1. Open Active Directory Users and Computers:

    - Navigate to Start > Administrative Tools > Active Directory Users and Computers.

2. Create an Organizational Unit (OU):

    - Right-click on your domain, select New > Organizational Unit.
    - Name this OU SYS255.


![image](https://github.com/user-attachments/assets/7ef48fcd-ec10-43c4-9f79-ebc94224c49b)


3. Create Child OUs for SYS255:

    - Within SYS255, create three child OUs:
        - Accounts
        - Computers
        - Groups


![image](https://github.com/user-attachments/assets/58304f0e-9b3c-4572-b083-0ad4e0962e96)

# Create The Users and Groups


1. Create Users in the Accounts OU:

    - Right-click on SYS255\Accounts > New > User
    - Create three users: Alice, Bob, and Charlie
    - While creating accounts, uncheck the option requiring users to change their password at the first login for this lab and check "Password never expires"

2. Add your workstation (wks01-yourname) to the Computers OU you just created

    - just drag and drop the workstation into the computer OU

3. Create a Security Group in the Groups OU:

    - Right-click SYS255\Groups > New > Group.
    - Create a global security group named custom-desktop.
    - Add Alice and Bob to this group as members, leaving Charlie out.


***


# Configuring Group Policy

Now, we are going to delve into the group policy manager to assign users, groups, etc. to specific functions like defining User level settings.

Using Group Policy Management
-

1. Open Group Policy Management:

    - Go to Start > Administrative Tools > Group Policy Management.

2. Create a User-Level Group Policy:

    - Right-click SYS255 in Group Policy Management, and create a new Group Policy Object (GPO) called sys255-desktop.

    - Right-click on sys255-desktop and choose Edit.

3. Set the Security Filter:

    - By default, the GPO applies to all authenticated users. Modify this:
        - Add custom-desktop to the Security Filtering section.
        - Remove Authenticated Users.
        - Add Domain Computers as a security filter.
        - Go to the Delegation tab, click Advanced, and deny Apply Group Policy for Domain Computers.

4. Edit the Group Policy - User Configuration:

    - Navigate to User Configuration > Administrative Templates > Desktop.
    - Find Remove Recycle Bin Icon from Desktop, right-click and select Edit.
    - Set the policy to Enabled and apply.

5. Verify:

    - Apply the policy and close the Group Policy editor.
    - Log into WKS01 as Alice and confirm the desktop no longer shows the Recycle Bin icon.
    - Run gpresult /r to confirm the policy was applied.


# More GPO Configuration

1. Create a Computer-Level GPO:

    - In Group Policy Management, right-click SYS255\Computers and create a new GPO called DisableLastLogin.

2. Set the Security Filter:

    - As with the user policy, modify the security filter to include Domain Computers, and remove Authenticated Users.

3. Edit the GPO - Computer Configuration:

    - Navigate to Computer Configuration > Administrative Templates > System > Logon.
    - Find the Do Not Display Last User Name setting, right-click, and choose Edit.
    - Set the policy to Enabled.

4. Apply and Verify the GPO:

    - Run gpupdate /force on WKS01 to apply the policy.
    - Run gpresult /scope computer /r to confirm that the policy was applied.
    - Sign out of WKS01 and verify that the last logged-in user is no longer displayed.

