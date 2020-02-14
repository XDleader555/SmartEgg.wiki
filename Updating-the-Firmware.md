## Installing prerequisites
1. Download and install the SiLabs CP2104 Driver:\
https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers
2. Download and install python 3: https://www.python.org/<br>
During setup, make sure to add python to PATH, otherwise the next command may not work.<br>
<img src="https://github.com/XDleader555/SmartEgg/raw/master/Resources/Python%20Path.jpg" width="384"><br>
3. Open cmd.exe and run ```pip install esptool```<br>

## Running the firmware updater
1. Download the latest ```Release.X.X.X.zip``` from the release page:<br>
https://github.com/XDleader555/SmartEgg/releases/
2. Extract the zip and open the extracted folder.<br>
3. Connect the SmartEgg Device to your computer using a USB Micro B cable.
4. Run ```FlashAll.bat```<br>
The updater will display a list of COM ports for you to select from.<br>
Select the port corresponding to the SmartEgg Device and press Enter.<br>
<img src="https://github.com/XDleader555/SmartEgg/raw/master/Resources/COM%20Port.jpg" width="256"><br>
The updater will take approximately a minute, and will prompt you to ```press any key to exit``` after it is done.<br>
5. Connect to the SmartEgg per the [Dropping and Recording](https://github.com/XDleader555/SmartEgg/wiki/Usage:-Dropping-and-Recording) instructions and verify you are on the latest release.

Repeat steps 3 to 5 for additional SmartEgg Devices.