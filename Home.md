# RoboticSimulatorServer
Welcome to the wiki for the RoboticSimulationServer. This application is needed, if you want to control a siumlated robotic arm in V-REP with the _RobiticSimulationController_. The device on which the application is running should support Bluetooth and should have access to control the robotic arm in the V-REP simulator.

## Server
The server is like a middle ware between the app and the simulation, because it isn't possible to establish a connection between the app and the simulator through Bluetooth. So the Server communicates with the app through a Bluetooth-connection and with the simulator through localhost.

The _RoboticSimulatorServer_-class is the main component in the project. It controls the communication flow and the other components. The class itself doesn't communicate with the app or the simulator. It only gets the received data from the app and the simulator and pass the data on to another component how handles it.

The two other component how are communicating and with the app and the simulator are the _VRepController_ and the _ConnectionThread_.

## Communication with the App 
ToDo

## Communication with V-REP
ToDo

