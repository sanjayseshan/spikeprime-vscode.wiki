The hub requires the use of the LEGO VM to run python programs. The general structure of a program is as follows (this does not apply for the new spike api):

<b>If you are running a firmware newer than ~August 2020, you must follow the instructions in https://github.com/sanjayseshan/spikeprime-vscode/wiki/SPIKE-API instead. This should apply to the new MINDSTORMS also.</b>

~~~
import hub
from runtime import VirtualMachine

def printsp(text):
  print("TXTSPTXT"+text+"TXTSPTXT")

def endprogram():
  printsp("PROGEXITPROG")

# When program starts
async def on_start(vm, stack):
  # your program from here
  for i in range(11):
    # Set LED color
    hub.led(i)
    printsp(str(i))
    # Sleep 1 second
    yield 1000
  # to here
  endprogram()

def setup(rpc, system):
  vm = VirtualMachine(rpc, system, "")
  vm.register_on_start("", on_start)
  return vm
~~~

* Use printsp(string) to print as it will help VS Code extrapolate the text from the serial messages. Use the Start SPIKE PRIME Program in VS Code to view print outs. Ctrl-C in the terminal will kill the serial port viewer, but not the program itself - use the brick buttons for that. When abruptly closed, the brick's navigation ui may crash - you will have to reboot the brick to play or upload other programs.
* Use endprogram() so that the serial reader exits properly.


### Importing functions from another program
Write the functions in another program just as you would for regular python. Install ampy on your computer to transfer files to an arbitrary place on the hub:
~~~
pip3 install adafruit-ampy
~~~
In a command prompt/terminal in the proper directory, upload the your file to the root folder (not projects). E.g.
~~~
ampy -p COM7 put spikelib.py /spikelib.py
or
ampy -p /dev/ttyACM0 put spikelib.py /spikelib.py
~~~
Then in your program, you can use `import spikelib` and access any functions as you would regularly. Note that after using ampy, you will have to reboot the brick to download any programs or access the UI.