# Deliverables
Deliverable 1:

Deliverable 2:

Deliverable 3:

Deliverable 4:

Deliverable 5:

Deliverable 6:

Deliverable 7:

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
