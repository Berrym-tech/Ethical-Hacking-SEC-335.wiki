# Deliverables
Deliverable 1:

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/36b6e037-b158-44e2-9756-4fc6491df330)
![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/d858a8c8-1cfc-4721-afed-c64e2a8ab7dd)

Deliverable 2:

MD5

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/57395828-cc52-4070-9836-c1ab6652c18f)
![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/686c5fca-d10b-4ce2-8b41-ba81c8f9a6f5)


SHA256

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/c746debd-4298-45cd-b171-c06e4a516d15)

# Commands
The main commands I used for this lab are below and in order of when I used them.

* sudo -su
* zcat /usr/share/wordlists/rockyou.txt.gz > /home/champuser/Desktop/passwords.txt
* exit
* cd /home/champuser/Desktop
* cat passwords.txt

From here I chose a random password from the list of passwords. I used 7seven7 as my password.

Next I ran the commands 

* echo -n 7seven7 | sha256sum
* echo -n 7seven7 | md5sum

This gave me the outputs of both the sha256 hash as well as the md5 hash.