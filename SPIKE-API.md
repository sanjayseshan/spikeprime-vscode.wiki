The SPIKE api via `import spike` is the new api used in the official software. To use this, uploaded programs need to be labelled as `python`. To do so, a modified version of the uploader is needed: https://raw.githubusercontent.com/sanjayseshan/spikeprime-tools/master/spiketools/spikejsonrpcapispike.py

Replace `C:\spiketools\spikejsonrpc.py` or `~/spiketools/spikejsonrpc.py` with this file to use the new api style. Remember to rename the file.

This is the new recommended API. 

Get the API docs from the official software (if you are using linux, it will run somewhat via wine) or http://sanjay.seshan.org/spikeprime-tools/spike.html.

Here is a sample program:
~~~
from spike import PrimeHub, LightMatrix, Button, StatusLight, ForceSensor, MotionSensor, Speaker, ColorSensor, App, DistanceSensor, Motor, MotorPair
from spike.control import wait_for_seconds, wait_until, Timer

hub = PrimeHub()

hub.light_matrix.show_image('HAPPY')
motor = Motor("A")
motor.run_for_degrees(800)
~~~

# Intellisense:

To get a basic intellisense, download https://raw.githubusercontent.com/sanjayseshan/spikeprime-tools/master/spiketools/hub/spike.py and place it in the same folder as your program. This is a dummy spike import which will provide dummy references and usage comments for the built-in spike API. This was created by @jeffdamp.