The following were extracted from a scratch program, which was then extracted from the hub in its micropython format. This is also incomplete and only partially working (cannot figure out the problem with the sensor), but it will run better asynchronously (e.g. use `await  run_motor_for_degrees(vm,"A",90,100)` in a program).

```
from util.constants import BOOLEAN, NUMBER, STRING

from util.scratch import clamp

from util.sensors import get_sensor_value

import hub

def run_motor_for_degrees(vm,port,degrees,speed):
    await vm.system.motors.on_port(port).run_for_degrees_async(degrees, speed, stall=vm.store.motor_stall(port), stop=vm.store.motor_stop(port))

def run_motor(vm,port,speed):
    vm.system.motors.on_port(port).pwm(speed, stall=vm.store.motor_stall(port))

def read_color_sensor(port, mode):
    if mode == "color":
        sensor_value = get_sensor_value(port, 0, -1, (61,0))
        if sensor_value is None:
            sensor_value = -1
        return sensor_value
    if mode == "reflected":
        return get_sensor_value(port, 1, -1, (61,0))


def run_motor_pair(vm,port1,port2,speed1,speed2):
    vm.store.move_pair((port1, port2))
    pair = vm.system.move.on_pair(*vm.store.move_pair())
    pair.start_at_powers(speed1, speed2)

def set_motor_mode(vm,port,mode):
    if mode == "stop":
        vm.store.motor_stop(port, 1)

def run_motor_pair_for_degrees(vm,port1,port2,degrees,speed1,speed2):
    vm.store.move_pair(("B", "D"))
    pair = vm.system.move.on_pair(*vm.store.move_pair())
    await pair.move_differential_speed_async(degrees, speed1, speed2, stop=vm.store.move_stop())



def read_touch_pressed(port):
    return get_sensor_value(port, 1, 0, (63,)) == 1

def read_touch_pressure(port):
    return get_sensor_value(port, 0, 0, (63,))

def read_ultrasonic_distance(port):
    sensor_value_1 = get_sensor_value(port, 0, 200, (62,))
    if sensor_value_1 is None:
        sensor_value_1 = 200
    return sensor_value_1

def read_gyro():
    return get_sensor_value("position", 0, 0, ())
```