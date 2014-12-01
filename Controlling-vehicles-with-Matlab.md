IMCJava also provides a simplified API that allows Matlab scripts to connect to vehicles in the same network and command them via waypoints.

## Adding IMCJava to Matlab
In order to be able to access this API, you should add IMCJava support in Matlab:
```matlab
javaaddpath('path/to/libimc.jar')
```
You should also import the package **pt.lsts.imc.control**:
```matlab
import pt.lsts.imc.control.*
```
Now, you can connect to a vehicle named _'lauv-xtreme-2'_ by using the following expression:
```matlab
myVehicle = ControlLink.acquire('lauv-xtreme-2', 30000)
```
Where, _30000_ is the amount of time (in milliseconds) to wait for the vehicle to become visible.
If no exception is thrown, this means that the vehicle started executing a special behavior which will make it accept waypoint commands only from your Matlab application.
You can query the current vehicle position by using the command:
```matlab
pos = myVehicle.getPosition()
```
Also, you can command the vehicle to go to a different location by sending it the desired coordinates:
```matlab
myVehicle.guide(41.02343, -8.242333, 4, 1.2)
```
Bear in mind that you shoud provide the WGS84 coordinates of the desired location plus a desired depth or altitude from the ground/bottom (negative value). In the previous expression, _41.02343_ is the desired latitude, _-8.242333_ is the desired longitude, _4_ is the desired depth and _1.2_ is the desired speed (in meters per second).

After a vehicle is commanded to go to a waypoint, it will continue going towards that location until it arrives there or a new waypoint is commanded. After a vehicle arrives at the waypoint, if the waypoint is underwater it will continue loitering around that location (going around in circles to maintain the depth) if the waypoint is on the surface, the vehicle will turn off its motor and let itself drift up to 20 meters away from the desired location.

In order to check if the vehicle as arrived at the destination, you can use the following methods:
```matlab
myVehicle.arrivedZ()  // has the vehicle arrived at the desired depth/altitude?
myVehicle.arrivedXY() // has the vehicle arrived at the desired horizontal location?
myVehicle.arrived()   // has the vehicle arrived at the desired location (both XY and Z)?
```

