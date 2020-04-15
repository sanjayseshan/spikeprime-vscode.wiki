The hub requires the use of the LEGO VM to run python programs. The general structure of a program is as follows:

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