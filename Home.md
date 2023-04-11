In the BIOS, look up the following system spec information. Provide a screenshot of the information and describe where in the BIOS you found it:
Motherboard
General/System Information
CPU
General/System information
Amount of RAM installed 
BIOS firmware version
1. * All information found in Settings-General-System Information 


Lookup the BIOS menu that allows you to disable USB ports. Include a photo.
System Config/ Drives 

Note: this is different than the settings which enable booting from usb.

Part 2: Clearing the CMOS
In this part of the lab, you will attempt to clear the CMOS. Clearing the CMOS will revert BIOS back to its factory default settings. It may also take some time for the CMOS eletrically discharge. Take care to perform Part 2 before Part 3-4 in this lab assignment, to avoid inadvertently clearing your desired settings.

Note the System Date and System Time on the Main menu. Shut down the computer.
As always, don’t touch PC internals until you’ve confirmed power cable is disconnected, PSU set to 0, and your body is free of static charge.
Carefully remove the CR2032 battery from the motherboard. Wait five minutes.
Reinsert the CR2032 battery. Plug in power, switch power to 1, and boot the PC. Go back into BIOS.
Include a photo of the warning message and altered time setting.
Describe the process you used to clear the CMOS. Describe what all changed, and explain why it changed.
Adjust System Date and Time to correct values.

*  1. Had no issues. Tab was a little different than in the demo, but figured it out
   2. I did however pull out the CMOS before lunch so i had to re pull it out again
   3. It did change the time, and it did change the OS. 



Part 3: Boot Sequence

Found in General Settings Boot Sequence section. Had to unselect both HD and SSD 
Change boot order to prioritize USB over HDD.

What boot mode is your BIOS currently set to use, UEFI or Legacy? Include a photo.
* 1. Boot mode was set to Legacy. i switched it over from HD/SSD to USB


Part 4: Securing BIOS
If you’re distributing physical computers to a workforce as company-administered property, consider securing the BIOS with an administrator password.

Once configured, include a photo of the BIOS prompting you for a password.
Describe the procedure you used to configure a password.

* 1. Went to Security/ Admin password which i then set up. It grayed out all other password settings until i restarted the computer where it then let me remove the password requirement. 



Part 5: Enabling Virtualization

Capture a photo of your virtualization settings.
* 1. 