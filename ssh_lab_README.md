# Ssh Lab

## Page 1

SSH Lab  
This lab you’ll be learning how to take advantage of an open SSH port using brute force. 
You will need to have the previous workspace lab done since this is a continuation of 
the previous lab where you Nmap your Meta3 machine and stored the info inside your 
workspace. I will also be leaving out certain commands that I feel you should have a 
handle on. 
 
Step 1.  Open Terminal and make yourself root user. 
 
Step 2. Start the postgresql services and the msf database by using the command 
“service postgresql start” followed by “msfdb init”. You need to do this since the 
postgresql service is required for the msfdb and msfdb is needed for your workspace. 
I’m not going to explain why msfdb is needed for the workspace because I explained it 
in class and because I want you to also look up the info for yourself. 
 
 
Step 3. Now launch the msfconsole. Remember you can launch it with banner user 
“msfconsole” or “msfconsole -q” if you dislike the banner.

### Screenshots

![Screenshot](./ssh_lab_images/page_1_img_1.png)

![Screenshot](./ssh_lab_images/page_1_img_2.png)

![Screenshot](./ssh_lab_images/page_1_img_3.png)

## Page 2

Step 4. Now we want to continue from the workspace we used in the previous lab. To 
do this we do “workspace -v” This is to see which workspaces has info from our last 
Nmap such as services and etc recorded. Swap over the workspace if you’re not on the 
correct one using “workspace <name of workspace>” but remove the brackets 
 
If you’re doing this lab again you see that I don’t have any vulns and creds and you do. 
Don’t worry I deleted my workspace to do it from the start, so it won’t confuse future 
student.  
 
Step 5. Now that you’re on the correct workspace, you want to type “services” this 
allow you to see all the protocol that’s open on the meta3 machine. We know this 
because we Nmap meta3. For this lab we’re trying to gain remote access and the 
easiest way do so is using ssh. So we’re going to search for auxiliary module using the 
built in search in msfconsole. Type “search type:aux ssh”

### Screenshots

![Screenshot](./ssh_lab_images/page_2_img_1.png)

![Screenshot](./ssh_lab_images/page_2_img_2.png)

## Page 3

Step 6. There’s a bunch of auxiliary module for ssh but we’re going to use module 15 
since this one is used for checking login and we’re going to use this to brute force the 
pass. To use this type “use 15” you can also type out the full name but doing use 15 is 
a lot easier. 
 
 
Step 7. Now that we’re on this module we want to type “options” since we’re going to 
change the parameter such as where the username file is rhosts (target machine ip) 
and etc. 
 
 
Step 7. Open up your Metasploitable 3 vm check your ip. Since this is the ip you’re 
going to use for the rhosts. After you check you want do “set rhosts 10.0.2.20” 
remember my Metasploitable 3 ip might be different. 
 
 
Step 8. Next, you’ll want to set your user_file. This is the file that has a store of 
username that msfconsole can refer to, to try and brute force the login info. To do this 
type “set user_file /usr/share/wordlists/metasploit/unix_users.txt”

### Screenshots

![Screenshot](./ssh_lab_images/page_3_img_1.png)

![Screenshot](./ssh_lab_images/page_3_img_2.png)

![Screenshot](./ssh_lab_images/page_3_img_3.png)

![Screenshot](./ssh_lab_images/page_3_img_4.png)

## Page 4

Step 9. Now the last parameter you need to set is the user_as_pass parameter. “set 
user_as_pass true”. I want you to think about why we would want to this to true 
instead of having a separate file just for the password. Because we can do that, we’re 
just not going to do it for the purpose of this lab. 
 
 
Step 9.5 This step is optional but I like to do this, set verbose to true via “set verbose 
true” this will allow you to see the output instead of just staring at a screen with nothing 
while it’s running in the background. 
 
 
Step 10. Now just type “run” and when it’s complete you can do “workspace -v” again 
to see the vulns and creds column got updated to 1. 
 
 
Step 11. View your creds via “creds”. You should see that the user and pass is both 
vagrant. So, you know you can use this to ssh into your Metasploitable 3 using the “ssh 
vagrant@10.0.2.20”

### Screenshots

![Screenshot](./ssh_lab_images/page_4_img_1.png)

![Screenshot](./ssh_lab_images/page_4_img_2.png)

![Screenshot](./ssh_lab_images/page_4_img_3.png)

![Screenshot](./ssh_lab_images/page_4_img_4.png)

## Page 5

Now you’re done with this lab. If you want to view the commands that you can, you can 
type “help”. I also want you to try and see if you can create a file on your 
Metasploitable 3 machine using the SSH connection.

### Screenshots

![Screenshot](./ssh_lab_images/page_5_img_1.png)
