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
