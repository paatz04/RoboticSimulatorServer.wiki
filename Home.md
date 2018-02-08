# RoboticSimulatorServer
Welcome to the wiki for the RoboticSimulationServer. This application is needed, if you want to control a siumlated robotic arm in V-REP with the _RobiticSimulationController_. The device on which the application is running should support Bluetooth and should have access to control the robotic arm in the V-REP simulator.

## Server
The server is like a middle ware between the app and the simulation, because it isn't possible to establish a connection between the app and the simulator through Bluetooth. So the Server communicates with the app through a Bluetooth-connection and with the simulator through localhost.

The _RoboticSimulatorServer_-class is the main component in the project. It controls the communication flow and the other components. The class itself doesn't communicate with the app or the simulator. It only gets the received data from the app and the simulator and pass the data on to another component how handles it.

The two other component who are communicating with the app and the simulator are the _VRepController_-class and the _ConnectionThread_-class.

## Communication with the App 
The _RoboticSimulationServer_-class gets an established Bluetooth-connection from the _BluetoothManager_-class as a _ConnectionThread_-class. The _ConnectionThread_-class itself is a thread and so works individually from the server. If it gets a message it passes the message on to the server. The server checks if the message is correct and converts it into a command to move the robotic arm into the simulation. 

If the Bluetooth-connection closes the server accepts new connections and so it is possible for other controllers to connect with the server.

## Communication with V-REP
At the startup the _VRepController_-class establishes a connection to the simulator. Afterwards the class provides a few methods with which it is possible to move parts of the robotic arm and get some status of the simulator, for example the color of an picked up objekt.

