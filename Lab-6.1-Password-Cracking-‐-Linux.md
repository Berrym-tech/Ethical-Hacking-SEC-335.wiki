# Deliverables
Deliverable 1:

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/881ebbad-75db-40b8-b2ec-ead65ea1be0e)
![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/01d14d19-118e-48f8-8d5c-13100b0e85ce)

Deliverable 2:

After this I looked around in the server by running the command
* ls

I found a file called hashes.txt so I used the command
* cat hashes.txt

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/51aa3922-4238-419a-b9c5-fc2bc3a22478)

from here I found the output of the hashes and did some research. I found out that the algorithm being used was SHA512 as well as Salt.

Deliverable 3:

![Capture](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/d0e1d318-fd7e-4950-9ac0-5d7ce44b91c1)

The Salt in the encrypted line is $poPWvLT/CfA/sxS/$
The Hashed Salt + Password is lHbu1oMqRV2aM18fkFPbJw25U2.POqhonSmaUpbzPIPVKl2IxS86Qq8q9v3fY6qlWwbmqekbL3g1vtPmlQ/

Deliverable 4

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/f87f79d7-65fd-4240-8b29-63deccc8dde6)

Deliverable 5:

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/7e96275a-d3c5-4a4c-a4e6-8d48defc3c66)

Deliverable 6:



# Steps
First we had to install the seclists package. I did this by running the command:
* sudo apt install seclists

Next I had to crack a password for pippin whose real name is peregrin as shown as below:

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/ef4c7f30-ebd4-40da-a1af-b60b695f651e)

After I cracked this password, I used ssh to get into the computer. From here I got into root and then used the command

* tail -n 3 /etc/passwd

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/fde4c50e-707d-44f3-bd5d-15d6cc492d6b)

using this I got the last 3 login attempts. After this I ran another command to get the hashes for all of this:

* tail -n 3 /etc/shadow

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/7612cc65-2b10-4c62-9d71-a51f1bd16626)

After this I looked around in the server by running the command
* ls

I found a file called hashes.txt so I used the command
* cat hashes.txt

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/51aa3922-4238-419a-b9c5-fc2bc3a22478)

from here I found the output of the hashes and did some research. I found out that the algorithm being used was SHA512 as well as Salt. After this we had to find Galadriel's Shadow entry and decipher what the Salt was and what the Salt + Password was. The data is shown below:

![Capture](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/d0e1d318-fd7e-4950-9ac0-5d7ce44b91c1)

The Salt in the encrypted line is $poPWvLT/CfA/sxS/$
The Hashed Salt + Password is lHbu1oMqRV2aM18fkFPbJw25U2.POqhonSmaUpbzPIPVKl2IxS86Qq8q9v3fY6qlWwbmqekbL3g1vtPmlQ/

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/8849555d-594b-4265-9861-203b2c66f03c)
