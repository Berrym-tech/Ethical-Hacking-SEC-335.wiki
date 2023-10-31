# Deliverables

Deliverable 1:

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/31c15c88-489c-41ea-bbb6-d698e8a3b021)

Deliverable 2:

The octal code/numerical value is 0421401401 = 17 for ./effective_users. The octal code/numerical value for /usr/bin/passwd is 0424755401401 = 4771

Deliverable 3:

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/26f0a003-87e3-42a1-a080-d470c5102fef)

Deliverable 4:

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/c25644cc-b6a9-4cb4-b3f7-0bf455c6deb0)

Deliverable 5:


Deliverable 6:


Deliverable 7:


# Steps

the first steps I took were to create a new file called effective_user.c and create a new folder for Week_10 and then move the effective_user.c into the Week_10 folder:

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/a2730df0-232c-4430-8c60-e52ac9f98d88)

The first step in this lab is to copy all the code written in C shown below:

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/080105e5-61cf-40fb-8018-6ba1abadfb9e)

Now that you have successfully created the script, you can run it by using the commands seen below:

* gcc effective_users.c -o effective_user
* ./effective_user
* sudo ./effective_user

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/9ff2131b-7cb9-462a-bac6-912938d21926)

Now that this is done, take a look at the octal permissions of the effective_users file. r = 4, w = 2, x = 1, - = 0. To look at the persmissions run the command

* ls -l effective_users

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/f3857878-3dd9-4dac-a541-34b3fa334019)

Now that you know how to calculate the numerical value and know where to find it, The numerical value for the permissions is 0421401401 = 17. Repeat the same steps for /usr/bin/passwd.

* ls -l /usr/bin/passwd

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/f6e38eb2-2faa-4199-b739-8659f33ea694)

For this s has the numerical value of 4755. So the overall numerical value is 0424755401401 = 4771. After this is done you need to change the ownership of the effective_users file from champuser or your named user to root. the command to do this is below:

* sudo -su
* chown root:root effective_users (Name of program)

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/d8e39aa5-5f6c-4654-b656-4c95cd736393)

Now that this is done move on to finding a means to search for suid programs across your kali system. To do this part you will need to up the permissions of the file. Use the following commands to complete this part

* sudo su
* chmod 4755 effective_users
* find / -perm -4000 2>/dev/null

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/9ec2d468-879a-4b07-affc-ec6650d7a605)

Now that this is done, login to 10.0.17.200 using your cyber.local credentials and then run the following commands:

* 








# Reflection