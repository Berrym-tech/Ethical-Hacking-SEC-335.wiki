# Deliverables

Deliverable 1:

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/d4924ae9-cea9-4c2b-833a-50bd7f62e2c6)

# Steps

To start off you need to reboot your Kali box then press space to enter into the boot menu like below:

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/21f33ff8-56bb-410c-9f24-20b2519017d2)

From here press E when hovering over the Kali GNU/Linux selection. After this is done locate the quiet splash portion of the code:

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/6c7a79b0-e4b9-47ec-879b-234b39f563fe)

After you have found this input the command:

* single init=/bin/bash

Once this is done, it will open up a command prompt in root and you will need to run some commands:

* mount -rw -o remount /
* passwd (change password after this runs)
* df -h
* sync
* umount /

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/d4924ae9-cea9-4c2b-833a-50bd7f62e2c6)

After all of this is done power cycle the Kali box and you are done with the lab.