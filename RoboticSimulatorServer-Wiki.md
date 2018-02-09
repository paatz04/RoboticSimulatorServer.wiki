# RoboticSimulatorServer
Welcome to the wiki for the RoboticSimulationServer. This application is needed, if you want to control a simulated robotic arm in V-REP with the _RoboticSimulatorController_. The device on which the application is running should support Bluetooth and should have access to control the robotic arm in the V-REP simulator.
## Structure
### Server
The server is like a middle ware between the app and the simulation, because it isn't possible to establish a connection between the app and the simulator through Bluetooth. So the Server communicates with the app through a Bluetooth-connection and with the simulator through localhost.

The _RoboticSimulatorServer_-class is the main component in the project. It controls the communication flow and the other components. The class itself doesn't communicate with the app or the simulator. It only gets the received data from the app and the simulator and pass the data on to another component which will handle it.

The two other components that are communicating with the app and the simulator are the _VRepController_-class and the _ConnectionThread_-class.

### Communication with the App 
The _RoboticSimulationServer_-class gets an established Bluetooth-connection from the _BluetoothManager_-class as a _ConnectionThread_-class. The _ConnectionThread_-class itself is a thread and so it works independently from the server. If it gets a message it passes the message on to the server. The server checks if the message is correct and converts it into a command to move the robotic arm into the simulation. 

If the Bluetooth-connection closes the server accepts new connections and so it is possible for other controllers to connect with the server.

### Communication with V-REP
At the startup the _VRepController_-class establishes a connection to the simulator. Afterwards the class provides a few methods with which it is possible to move parts of the robotic arm and get some status of the simulator, for example the color of an picked up object.

### Simulation
ToDo

## Future Work

### Simulation Thread
Until now the status of the simulator is only checked, _VRepController_-class sends a commando to the simulator. So when a status changes and there is no commando send to the simulator, the status wouldn't be checked and sent to the app. So the it would be better, if there is a thread who is periodically checking, if a status has changed.

### Connection interruption
The most common connection interruptions are catched, but a few, like example if we deactivate Bluetooth while the server searches for a controller are handled. If the connection to the simulator is closed it would be tried to reopen the connection, but there is no timeout, so the server would try to reconnect with the simulator forever.

### Gamification
Until now there is a little bit of gamification, but it would be possible to make out of the project a whole game. One solution would be to set a time limit for grabbing the boxes. 

