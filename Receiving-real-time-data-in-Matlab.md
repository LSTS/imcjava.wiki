IMCJava is a Java library than can be used by any Java application (Android included) to receive and send IMC messages. Moreover, you can also import this Java library in Matlab to receive real-time data and control vehicles that are connected to the same network.

## Importing the IMCJava library in Matlab
From Matlab you can add the library **libimc.jar** to Matlab by entering the following command:
```matlab
javaaddpath('/path/to/libimc.jar')
```
Also, you should be interested in importing packages required for sending and receiving messages:
```matlab
import pt.lsts.imc.*
import pt.lsts.imc.net.*
```

## Using IMCProtocol to interact with a network of vehicles



