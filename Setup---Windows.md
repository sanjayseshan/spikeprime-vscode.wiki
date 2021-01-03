Tested on Windows 10. Should work on Windows 7 also if the proper SPIKE/pyboard drivers are installed.
## Installation
1) Download the latest VS Code (currently 1.44.0) from https://code.visualstudio.com/ and install it. The default options will work.
2) Go to Control Panel and uninstall all exising versions of Python if needed
3) Install the latest version of Python 3 from https://python.org/. Enable the "Add Python to PATH" option at the bottom of the install window and chose "Install Now" <img src="https://docs.python.org/3/_images/win_installer.png">
4) Download https://github.com/sanjayseshan/spikeprime-tools/releases/download/v0.1.0/spikeprime-tools.zip and unzip it. Run the file (double-click) install.windows.bat to install to your hard drive on C:\. If the installer fails, try running as Administrator. Windows Defender might flag it as an unrecognized installer. Just allow it to run. If it continues to fail, it is probably because you forgot to add Python to your path or you installed Python 2.
5) Download https://github.com/sanjayseshan/spikeprime-vscode/releases/download/v0.1.0/spikeprime-0.1.0.vsix
6) Open VS Code and press Ctrl-Shift-P. Type in "Install from VSIX" and then select the spikeprime-0.1.0.vsix file you downloaded. <img src="https://github.com/sanjayseshan/spikeprime-vscode/blob/master/pictures/installvsix.JPG?raw=true">
7) Restart your PC

## Your first program
1) Somewhere on your computer, make a folder for your programs.
2) Open Visual Studio (VS) Code and do File --> "Open Folder" and select your new folder.
3) Press Ctrl-Shift-P and type "spike". You will see all the SPIKE PRIME commands. Select "Create new...program" and enter the name you want. Remember to end the file with the .py extension. You are ready to program, starting with the template:
<img src="https://github.com/sanjayseshan/spikeprime-vscode/blob/master/pictures/image.png?raw=true">

## Downloading to the hub
1) Plug in the SPIKE PRIME using USB. Bluetooth does work, but can be a but unstable, and it will show up under Ports also. Just use the standard "Add Bluetooth Device" method to add the hub.
2) Locate the serial port through Device Manager (you can find this in the Start Menu). Under ports, look for something named USB Serial Port or USB Serial Device. If there are many, try disconnecting the hub and reconnecting it to see which one disappears. Note down the id, which will be COMX (e.g. COM3, COM25, etc.). <img src="https://github.com/sanjayseshan/spikeprime-vscode/blob/master/pictures/devicemanager.JPG?raw=true">
3) Press Ctrl-Shift-P and type "spike". Chose to "Upload to SPIKE PRIME". Enter in the program slot id you want to upload to (similar to the SPIKE PRIME software - between 1 and 19 inclusive) and the serial port as determined in step 2. The process will be shown in the terminal below.
<img src="https://github.com/sanjayseshan/spikeprime-vscode/blob/master/pictures/upload.JPG?raw=true">
If it takes longer than ~30 seconds, try cancelling the command using Ctrl-C a couple times in the terminal window below and try again. If it continues to not work or give an error, you might have the wrong serial port, your firmware is outdated, or you have a SPIKE PRIME software window open.

You can try the other commands in the list as needed. Note that you have to set your default terminal to Command Prompt (cmd.exe) to use "Start program" feature. See https://stackoverflow.com/questions/44435697/vscode-change-default-terminal for instructions.

If you are running a firmware newer than ~August 2020, you must follow the instructions in https://github.com/sanjayseshan/spikeprime-vscode/wiki/SPIKE-API instead. This should apply to the new MINDSTORMS also.

