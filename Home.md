**Note these steps work for my DIY Kossel XL and won't work for you. Consider this a note to self.**

# Get the Repetier firmware code

Download the file 'configuration.h' from this repository.
Head over to the URL below and use the configation.h file as input for the new configuration.
Note that you can find the current version in the configuration file.
The URL to configure a new firmware version: https://www.repetier.com/firmware/v100/index.php

Last step in the configuration process is the download all the code including the created configuration.

Note that the content of the file uiconfig.h needs to be updated by hand before compiling.
Use K-diff to find the differences and adjust accordingly.

# Compile the Repetier firmware code
Unpack the downloaded zip-file that contains the code and configuration for the new firmware.
Make sure you have updated the file uiconfig.h as well.
Double click 'Repetier.ino' to open the Arduino IDE
From the menu:
* Tools/Arduino ARM (32 bits) boards/Arduino Due (Programming Port)
* Sketch/Verify/Compile
* Sketch/Export compiled Binary
* Sketch/Show Sketch Folder, in this folder you find the created firmware binary: 'Repetier.ino.arduino_due_x.bin'

# Upload the Repetier firmware binary to the Kossel XL:
Switch on the printer and give its Repetier-Server address in a browser:
http://192.168.178.130/
From the
* Click on the Kossel XL
* From the hamburger menu, select Firmware Upload
* Select 'Arduino DUE Programming Port' as Printer Board Type
* Click on 'Upload Firmware Image' and select the earlier created firmware binary: 'Repetier.ino.arduino_due_x.bin'