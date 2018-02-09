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
At the startup the _VRepController_-class establishes a connection to the simulator. Afterwards the class provides a few methods with which it is possible to move parts of the robotic arm and get some status of the simulator, for example the color of a picked up object.

### Simulation
Before using the application, the simulator must be already running. For this, the _roboticArmSimulator.ttt_ file must be opened in V-REP and run. This will make the robotic components start to move and when the mobile device connects then it will be able to move the robotic arm.

### Simulation control
You can tilt your device left or right to rotate the robotic arm. Also tilt it up or down to move the body part up or down, respectively. Additionally, there are two more buttons to move the arm tip up and down, one button to close the robotic hand and one button to open the hand. 

## Functionality
Boxes will move along a conveyor belt and the robotic arm must grab them. They come in three different colors: red, green or blue. And must be placed in a colored container with the same color. In this way, you can earn points that will be displayed in the simulator. If you miss one box, or mistakenly place it in a wrong container, then one point is subtracted.

## Using the application
The RoboticSimulatorServer consists of two main blocks: server and simulator. For using this server one must first run the V-REP scene as described before. After the V-REP scene is already running, and only after that, then the Java server is started and it will automatically connect to the V-REP simulation.

Once the V-REP simulation and Java server are properly running, then you can start to use the mobile application. Open the app in your Android device, look for the computer running the server and just connect to it. That's it. Now you are able to move the V-REP simulator from the smartphone.

## Future Work

### Simulation Thread
Until now the status of the simulator is only checked when _VRepController_-class sends a command to the simulator. So when a status changes and there is no command sent to the simulator, the status wouldn't be checked and sent to the app. So then it would be better, if there is a thread which is periodically checking, if a status has changed.

### Connection interruption
The most common connection interruptions are catched, but a few, like for example if we deactivate Bluetooth while the server searches for a controller, are not handled. If the connection to the simulator is closed it would try to reopen the connection, but there is no timeout, so the server would try to reconnect with the simulator without stop.

### Gamification
Until now there is a small gamification, but it would be possible to make the project a whole game. One solution would be to set a time limit for grabbing the boxes. 

