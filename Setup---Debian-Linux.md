Tested on Debian 10 Buster.

## Installation
1) Download the latest VS Code (currently 1.44.0) from https://code.visualstudio.com/ and install it (e.g. sudo dpkg -i code_1.44.0-XXX_amd64.deb or open with Software Installer)
2) Download https://github.com/sanjayseshan/spikeprime-tools/releases/download/v0.1.0/spikeprime-tools.tgz and extract it. Run the file install.debian.sh in the directory to install to your home directory. Depending on your setup, you might be able to simply double-click the install.debian.sh file to run setup (use the Run in Terminal option). Otherwise, use terminal and run "bash install.debian.sh" in that directory. It will automatically install python3 and needed dependencies from apt. You will be asked for your [root] password as necessary. <img src="https://github.com/sanjayseshan/spikeprime-vscode/blob/master/pictures/open-terminal.png?raw=true"> <img src="https://github.com/sanjayseshan/spikeprime-vscode/blob/master/pictures/terminal-linux.png?raw=true">
3) Download https://github.com/sanjayseshan/spikeprime-vscode/releases/download/v0.1.0/spikeprime-0.1.0.vsix
4) Open VS Code and press Ctrl-Shift-P. Type in "Install from VSIX" and then select the spikeprime-0.1.0.vsix file you downloaded.
<img src="https://github.com/sanjayseshan/spikeprime-vscode/blob/master/pictures/linux-vscode1.png?raw=true">

## Your first program
1) Somewhere on your computer, make a folder for your programs.
2) Open Visual Studio (VS) Code and do File --> "Open Folder" and select your new folder.
3) Press Ctrl-Shift-P and type "spike". You will see all the SPIKE PRIME commands. Select "Create new...program" and enter the name you want. Remember to end the file with the .py extension. You are ready to program, starting with the template:
<img src="https://github.com/sanjayseshan/spikeprime-vscode/blob/master/pictures/linux-vscode2.png?raw=true">

## Downloading to the hub
1) Plug in the SPIKE PRIME using USB. Bluetooth does work, but can be a but unstable. Just use the standard "Add Bluetooth Device" method to add the hub. Look for the serial port address under its settings and/or dmesg.
2) Locate the serial port using "sudo dmesg" in terminal. Look towards the end of the id of a USB ACM device and its id (e.g. ttyACM0). In the example below, the serial id would be /dev/ttyACM0 *do not forget the /dev part* <img src="https://github.com/sanjayseshan/spikeprime-vscode/blob/master/pictures/dmesg.png?raw=true">
3) Press Ctrl-Shift-P and type "spike". Chose to "Upload to SPIKE PRIME". Enter in the program slot id you want to upload to (similar to the SPIKE PRIME software - between 1 and 19 inclusive) and the serial port as determined in step 2. The process will be shown in the terminal below.
<img src="https://github.com/sanjayseshan/spikeprime-vscode/blob/master/pictures/upload-linux.png?raw=true">
If it takes longer than ~30 seconds, try cancelling the command using Ctrl-C a couple times in the terminal window below and try again. If it continues to not work or give an error, you might have the wrong serial port, your firmware is outdated, or you have the serial port open elsewhere (e.g. screen or a modem software).

You can try the other commands in the list as needed.

If you are running a firmware newer than ~August 2020, you must follow the instructions in https://github.com/sanjayseshan/spikeprime-vscode/wiki/SPIKE-API instead. This should apply to the new MINDSTORMS also.

