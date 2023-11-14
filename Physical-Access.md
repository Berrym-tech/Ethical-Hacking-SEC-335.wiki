# Deliverables:
Deliverable 1:

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/21776bd1-8387-494d-af5e-f7a2a528c6b2)

Deliverable 2:

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/5043063d-cecf-4ab8-9d83-30e5696899d2)

Deliverable 3:

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/701908ac-4dfe-4430-89cb-2fa5f33c8173)

# Steps:

To start this lab you first need to download and Install a windows 10 VM and open it through VMware Workstation. Once you have done this and logged in, power off your VM and make the changes shown below.

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/9498d277-fa37-4a34-b8d1-6af6466e2897)

After these changes have been made boot to kali through the BIOS.

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/08c62e2c-2db1-42bb-8dcc-b7f429a6792d)
![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/681bcffd-6eee-4da2-860a-3f910ef9cee7)

Now that Kali is installed, go to a terminal connection and get into root

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/626a753b-048c-44e8-b85e-2a8ef32a35b4)

From here use the fdisk command to list all disks and see where the Windows Disk is kept.

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/b46b3579-aaa9-476d-a6d7-c6b018388b9e)

For me the Windows Image is at the /Dev/Sda2 location. Now we need to run the following commands to mount the disk to a folder

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/f924eee9-9b0d-4dae-94a5-856066bbabcc)

Now that the image is correctly mounted we need to get into the file system or Windows/system32

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/e3b3171d-0d91-4c01-abad-ca2987a2127b)

From here we need to rename the Utilman.exe file to Utilman.old and then copy cmd.exe to Utilman.exe as shown as below.

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/23a96ebc-4b9b-4e5c-ba46-b32f1b8fdf6e)

Now that this is done, go back to Windows and click on the Icon next to the power button in the bottom right hand corner.

![image](https://github.com/Berrym-tech/Ethical-Hacking-SEC-335/assets/71224774/7ba347e7-079f-4af4-9147-341027d9decf)

This should now open up a Administrative terminal. From here create a new user and add them to the administrators group.

* net user kali /add
* net localgroup administrators kali /add

After these commands have run, restart your Windows VM and you can see you now have a newly made administrative account.


