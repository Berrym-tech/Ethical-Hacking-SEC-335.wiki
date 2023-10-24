# Deliverables
Resources I used for Deliverables 1-6 are at:

* https://dinohacks.blogspot.com/2019/09/audi-sqli-labs-lesson-1-walkthrough.html

Deliverable 1:

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/834a8eb0-fb40-403e-aa6d-747c8ce31bd7)

Deliverable 2:

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/13d91838-6afe-41d6-a3cd-0f774aeb3f14)

Deliverable 3:

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/3cc8b54f-4fce-472c-bc86-07a0a38f7b95)

Deliverable 4:

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/49ad715d-9a93-4c97-beeb-c284c842313a)

Deliverable 5:

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/d7dd8a4d-8ec8-478a-a4b9-05ebd11f5016)

Deliverable 6:

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/a37c6d01-3087-49eb-b78d-88687f10731b)

Deliverable 7:

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/0b2d0a0f-b993-4ef1-bbbd-91a869b3450c)
![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/70d5c46f-46d3-431b-9f5a-a55b5778f078)
![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/5f13d7b6-bef0-48e6-8e23-3f579ed0ab52)

# Steps
To start this lab we need to enable and start Mysql. The commands to do this are:

* sudo su
* systemctl enable mysqld
* systemctl start mysqld
* mysql_secure_installation

From here you follow the prompts it gives you and you answer these to the prompts shown below:

* Switch to unix_socket authentication (N)
* Change the Root Password (Y)
* Remove anonymous users (Y)
* Disallow root login remotely (Y)
* Remove test database and access to it (Y)
* Reload Privilege tables now (Y)

After this has been completed you need to clone the sqli-labs-php git repository to a newly made folder

* mkdir Week9
* cd Week9
* git clone https://github.com/skyblueee/sqli-labs-php7.git
* cd sqli-labs-php7
* cd sql-connections
* nano db-creds.inc

Once here make yourself a password.

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/f046d176-1be9-4d57-b610-6ffbab1aa272)

After you are done with this, start the service using the commands below:

* php -S 127.0.0.1:8090 -t .

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/67c5108d-ff0c-498a-ad21-ad50af6b7bd9)

Once the service has started, navigate to the loopback address in a web browser to see what you started:

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/0cc25c15-e9be-44cf-9b95-cb4c820544a8)
![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/cf1e663a-94ed-471f-86b8-c4d54e0696ed)

Next we need to modify the index.php file at ./week9/sqli-labs-php/Less-1/index.php. Once there you need to edit the file and add a //SEC335 portion in 2 parts. The portion you need to add is shown below:

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/7263a543-4369-40ca-8aaf-c141d9d55ff1)
![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/9886cd12-6210-42b2-895e-61a2cff1d26e)

After this is done start working on the Deliverables!