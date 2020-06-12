The Spike api via `import spike` is the new api used in the official software. To use this, uploaded programs need to be labelled as `python`. To do so, a modified version of the uploader is needed: https://raw.githubusercontent.com/sanjayseshan/spikeprime-tools/master/spiketools/spikejsonrpcapispike.py

Replace `C:\spiketools\spikejsonrpc.py` or `~/spiketools/spikejsonrpc.py` with this file to use the new api style. Remember to rename the file.

Get the api docs from the official software (if you are using linux, it will run somewhat via wine).

Here is a sample program:
~~~
from spike import PrimeHub, LightMatrix, Button, StatusLight, ForceSensor, MotionSensor, Speaker, ColorSensor, App, DistanceSensor, Motor, MotorPair
from spike.control import wait_for_seconds, wait_until, Timer

hub = PrimeHub()

hub.light_matrix.show_image('HAPPY')
motor = Motor("A")
motor.run_for_degrees(800)
~~~