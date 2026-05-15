# Workspace Lab

## Page 1

Workspace lab 
 
In this lab, you’ll learn how to create, switch, and use workspaces in the msfconsole. 
Workspaces in the very simplest term is basically a save state. When you’re trying to 
find out what ports and protocol is open on a network. You wouldn’t want to start over 
have to carry out reconnaissance every time. You want to keep your information stored. 
That’s where workspaces come in. You can Nmap a network and find out what ports is 
open and what services is running on the ports and record it using your workspace. 
Step 1. Open up your Kali Linux VM and open the terminal so you can make yourself 
root user. 
 
 
Step 2. Start the postgresql by using the command “service postgresql start”. Then 
you can check if it’s actually running by using the command “service postgresql 
status”. If you’re unable to input anything after checking the status, press “Ctrl + c”

### Screenshots

![Screenshot](./workspace_lab_images/page_1_img_1.png)

![Screenshot](./workspace_lab_images/page_1_img_2.png)

![Screenshot](./workspace_lab_images/page_1_img_3.png)

## Page 2

Step 3. Afterward you want to initialize the msf database by typing “msfdb init”. 
 
 
Step 4. Enter your msfconsole. You can do so by using the command I gave in the 
previous lab or you can do “msfconsole -q” the -q removes the banner and launches 
msfconsole in quiet mode.  
 
 
Step 5. Now you’ll want to check all the workspaces you have by typing the command 
“workspace -v”. This will displace all the workspace and their host, services, and etc. 
But if you just want to see which workspace, you’re on you can just type “workspace” 
This will display less info.  
 
 
Step 6. I only have 1 workspace so I’ll be creating another one using the command 
“workspace -a meta3” meta3 is just purely the name you use for this workspace so 
you can replace it with another name if you so feel. Then use the “workspace -v” 
command to see that you created it.

### Screenshots

![Screenshot](./workspace_lab_images/page_2_img_1.png)

![Screenshot](./workspace_lab_images/page_2_img_2.png)

![Screenshot](./workspace_lab_images/page_2_img_3.png)

![Screenshot](./workspace_lab_images/page_2_img_4.png)

## Page 3

Step 7. Now that you’ve created workspace meta3 we can Nmap our Metasploitable 3 
vm and find out what port and services is running on it. So launch your Meta 3 machine. 
You’ll also want to find the IP address because you’re going to need it to Nmap the 
machine. Make sure the Kali and Metasploitable 3 is on the same Nat Network. For me 
my IPv4 is 10.0.2.20. Yours might differ. 
 
 
Step 8. Now you’ve done all the prep and you’re ready to Nmap Meta3. To do so use 
the command “db_nmap -p- -sV -O 10.0.2.20” -p- is letting the nmap know to check 
every single port because we don’t know which one is open. -sV is to check what 
services is actually running on reach port because it’s possible to change which protocol 
actually run on each services instead of using the default. Finally -O is to check the 
operating system that the machine is running. This can take up to 5 minutes, so I 
recommend getting coffee, water, or whatever you want. 
 
 
Step 9. When the nmap scan finish you can type “workspace -v” to see that the 
amount of services has been updated. 
 
 
Step 10. If you want to see which ports is open and the protocol running on that port 
you have to type “services”

### Screenshots

![Screenshot](./workspace_lab_images/page_3_img_1.png)

![Screenshot](./workspace_lab_images/page_3_img_2.png)

![Screenshot](./workspace_lab_images/page_3_img_3.png)

## Page 4

Now you’re done with this lab. I want you to think about how this can be helpful in 
gaining access to the victim’s machine and what be one of your first steps to try and 
exploit the victim machine using this info.

### Screenshots

![Screenshot](./workspace_lab_images/page_4_img_1.png)
