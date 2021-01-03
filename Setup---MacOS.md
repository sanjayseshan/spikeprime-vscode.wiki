Tested on MacOS 10.14 Mojave and 10.15 Catalina.
## Installation
1) Download the latest VS Code (currently 1.44.0) from https://code.visualstudio.com/ and install it. The default options will work.
2) Install the latest version of Python 3 from https://python.org/. <img src="https://cdn.osxdaily.com/wp-content/uploads/2018/06/install-python3-on-mac.jpg">
4) Download hhttps://github.com/sanjayseshan/spikeprime-tools/releases/download/v0.1.0/spikeprime-tools.tgz and extract it. Run the file (double-click) install.macos.command to install to your home folder. 
5) Download https://github.com/sanjayseshan/spikeprime-vscode/releases/download/v0.1.0/spikeprime-0.1.0.vsix
6) Open VS Code and press Command-Shift-P. Type in "Install from VSIX" and then select the spikeprime-0.1.0.vsix file you downloaded.
<img src="https://github.com/sanjayseshan/spikeprime-vscode/blob/master/pictures/osx-vscode-vsix.JPG?raw=true">

## Your first program
1) Somewhere on your computer, make a folder for your programs.
2) Open Visual Studio (VS) Code and do File --> Open and select your new folder.
3) Press Command-Shift-P and type "spike". You will see all the SPIKE PRIME commands. Select "Create new...program" and enter the name you want. Remember to end the file with the .py extension. You are ready to program, starting with the template:
<img src="https://github.com/sanjayseshan/spikeprime-vscode/blob/master/pictures/code-osx.png?raw=true">

## Downloading to the hub
1) Open terminal from Applications -> Utilities -> Terminal
2) Run the following command: "ls /dev/tty.usb*" <img src="https://github.com/sanjayseshan/spikeprime-vscode/blob/master/pictures/osx-term-usb1.png?raw=true">
3) Plug in the SPIKE PRIME using USB. Bluetooth does work, but can be a but unstable. Just use the standard "Add Bluetooth Device" method to add the hub. You should be able to find the port by broadening the search to "ls /dev/tty*".
4) Run the following command: "ls /dev/tty.usb*" again and see what was added to the list. That is your serial port id. For example, it might say "/dev/tty.usbmodem366C377532381". <img src="https://github.com/sanjayseshan/spikeprime-vscode/blob/master/pictures/osx-term-usb2.png?raw=true">
5) Press Command-Shift-P and type "spike". Chose to "Upload to SPIKE PRIME". Enter in the program slot id you want to upload to (similar to the SPIKE PRIME software - between 1 and 19 inclusive) and the serial port as determined in step 2. The process will be shown in the terminal below.
<img src="https://github.com/sanjayseshan/spikeprime-vscode/blob/master/pictures/vscode-upload-osx.png?raw=true">
If it takes longer than ~30 seconds, try cancelling the command using Ctrl-C a couple times in the terminal window below and try again. If it continues to not work or give an error, you might have the wrong serial port, your firmware is outdated, or you have a SPIKE PRIME software window open.

You can try the other commands in the list as needed.

If you are running a firmware newer than ~August 2020, you must follow the instructions in https://github.com/sanjayseshan/spikeprime-vscode/wiki/SPIKE-API instead. This should apply to the new MINDSTORMS also.

