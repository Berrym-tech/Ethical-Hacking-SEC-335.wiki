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

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/16165a5b-9658-4e5f-8389-cc2a63ab211e)

Deliverable 6:

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/50ef6b1e-24d4-40a0-88e0-eeb5d9c037a0)

Deliverable 7:

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/9ce060d5-1dbd-44ac-9599-8502538db887)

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

* find / -perm -4000 2>/dev/null | grep -P '/(?!.*/)b.*'

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/9f604d41-94c1-4dc7-97fd-ab179d764d95)

Once this is done go back to your original terminal and create a new file called test.txt and put it in the /etc/ directory. Once this is done give it the permissions of Others write (o+w).

* sudo su
* nano /etc/test.txt
* chmod o+w /etc/test.txt

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/5a028a7f-7ce1-4c96-87ad-1e8a5843f2f3)

From here you need to find this file using a command line.

* find / -perm -o+w 2>/dev/null | grep 'etc' | grep 'test'

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/20614607-5e22-4f0a-86fd-4e129cf7d9e3)

Now the last thing we had to do was to get back into the rocky computer at 10.0.17.200 using your cyber.local credentials. Once in use the command line to find a World writable file that has been hidden.

* find / -perm -o+w -type f 2>/dev/null | grep -P '/(?!.*/)s.*' | grep -v 'sys' | grep -v 'proc'

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/2188a411-f956-47a2-88a4-97d68fe86afd)


# Reflection

Overall not a bad lab, it did contain a lot of things I already knew but I did need to do some research to find certain things out. For example I had to look up how to add permissions to a file using the Chmod command.