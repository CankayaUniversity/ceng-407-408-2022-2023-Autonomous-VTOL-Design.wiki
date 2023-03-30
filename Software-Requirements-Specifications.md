# 1. Introduction
An UAV VTOL design has two different system parts. These are software and hardware. In this project, our team members which are at mechanical engineering work on hardware. Also we are work on software part. At the software part, we will use image processing and other fly configurations like mission planning, flight control and data transmission.

## 1.1. Purpose
The goal of this software requirements specification (SRS) document is to offer a complete description of the requirements for a software system developed for image processing on UAVs (Unmanned Aerial Vehicles) and VTOLs (Vertical Takeoff and Landing). The system will be used to extract certain elements from pictures captured by a camera placed on a UAV VTOL platform. The system will be built to work with an existing platform that includes a Pixhawk flying controller, a Jetson Nano embedded computer, and a camera. The software system will be programmed to operate autonomously, allowing the UAV VTOL platform to fly and acquire photographs without human intervention. The software system's goal is to allow the UAV VTOL platform to independently recognize and categorize objects in real time. The software system will interpret photos obtained by the camera installed on the platform and extract certain information, such as the position, size, and orientation of items of interest. The software system will allow the UAV VTOL platform to carry out a variety of functions such as surveillance, monitoring, and mapping.

## 1.2. Scope
UAV VTOL system's software scope includes the creation of specific software systems to manage and operate the system's many components. Autonomous flying, picture processing, data transfer, and mission planning all require software systems. The following are included in the software scope:
 * Flight Control: The flight control software is in charge of managing the movement and behavior of the UAV VTOL. The software must be able to manage all of the physical components, including the flying controller, propulsion system, and power supply. It must also be able to accept and process sensor and other external inputs.

 * Image Processing: The image processing software is in charge of evaluating and processing pictures acquired by the camera on the UAV VTOL. Certain properties, such as the position, size, and orientation of objects of interest, must be extracted by the program. It must also be able to categorize items and detect environmental changes.
 * Data Transmission: The data transmission program is in charge of sending data and photos from the UAV VTOL to a ground control station or other external sources. The software must be capable of managing the communication system and ensuring safe and efficient data transmission.

 * Mission Planning: The mission planning software is in charge of planning and carrying out UAV VTOL flights. The software must be able to generate flight routes, establish objectives, and operate the system's numerous components. It must also be capable of adapting to changing situations and completing the task safely and effectively.

The software scope of a UAV VTOL system is important to the system's safe and efficient functioning. The software systems must be created to integrate with the physical components and allow the system to conduct a variety of activities independently. The software must be strong, dependable, and efficient, as well as adaptable to changing situations and surroundings.

## 1.3. Project Overview
The autonomous VTOL UAV project is designed to perform the tasks specified autonomously. The missions planned in this project are intended to be explained by flight control equipment and camera systems. The IDE, algorithm, and other related elements will be briefly discussed in this section. In addition, important topics such as User Features and Functional Requirements Overview will be mentioned, as well as some general phrases that will be used throughout the project.

### 1.3.1. Product Perspective
In the project, different algorithms and software environments will be used for autonomous data transfer, determination of flight path and tracking of objects. Target detection and target tracking algorithms (object tracking methods) will perform an image processing using the camera hardware. We will process the images in jatson nano and enable them to communicate with pixhawk. This is to use a communication protocol such as MAVLink, which is a messaging protocol designed for communication. MAVLink can be used to send commands to the Pixhawk such as take off, land or change altitude, and receive telemetry data such as GPS coordinates, altitude and battery level. MAVLink can also be used to transfer image or video data from the camera to the Jetson Nano for image processing.
We will also support image processing algorithms with deep learning algorithms. We will use the Python programming language for all of these.

### 1.3.2. Glossary
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-317a0a4d-7fff-3ed3-e21b-1205f0c0fd92"><div dir="ltr" style="margin-left:0pt;" align="left">

Term | Definition
-- | --
Actor | An actor can be user like a drone.It can be also another software system that interacts with the system
PixHawk | Pixhawk is a well-known open-source flight controller for unmanned aerial vehicles (UAVs). A UAV's central processing unit is a compact, powerful microprocessor board that controls its movement and behavior.
Jetson Nano| Jetson Nano is a compact, low-power computer targeted for AI and machine learning applications. It is part of the Jetson family of devices and was created by NVIDIA. It is widely utilized in robotics, autonomous cars, and edge computing, where it can execute complicated computations in real-time with minimal latency and great accuracy.
PX4 | PX4 autopilot, an open source flight control software platform for drones. 
Camera | A UAV VTOL camera is an imaging device that is installed on the unmanned aerial vehicle and used to take photos or video recordings during flight. These cameras are generally lightweight and tiny in order to have a minimal influence on the UAV's performance and mobility.
QGroundControl | QGroundControl is ground control station (GCS) software that allows you to monitor and control a drone in flight.
VTOL UAV | A unmanned aerial vehicle (UAV) is an aircraft that may be remotely controlled or fly autonomously using pre-programmed flight plans, or a combination of the two.

</div><br /></b>

### 1.3.3. User Characteristics
#### 1.3.3.1. Drone
The behavior of the drone is given below:

Movement: You can use the moveByVelocity method to move the drone in a certain direction at a specific speed, or the moveToPosition method to move the drone to a specific position in the simulated environment.

Orientation: You can use the rotateToYaw method to rotate the drone to a specific yaw angle, or the rotateByYawRate method to rotate the drone around its vertical axis at a specific rate.

Sensor readings: You can use the getImuData method to retrieve the drone's IMU (inertial measurement unit) readings, such as linear acceleration, angular velocity, and magnetic field strength. You can also use the getLidarData method to retrieve lidar scans from the drone's lidar sensors.

Data from the simulated environment: You can use the getImage method to retrieve images from the drone's cameras, the getGpsLocation method to retrieve the drone's GPS location, and the getPose method to retrieve the drone's position and orientation

#### 1.3.3.2. Jetson Nano and PixHawk
The Jetson Nano and Pixhawk are two independent gadgets with distinct functions. The Jetson Nano is a compact, low-power computer developed for AI and deep learning applications, whereas the Pixhawk is an open-source hardware and software platform for unmanned aerial vehicle (UAV) control and navigation.

But, it is feasible to combine the Jetson Nano with Pixhawk in a UAV system to improve its capabilities. By analyzing sensor data, conducting object identification and recognition, and making decisions based on the processed data, Jetson Nano can give high-level autonomy to the UAV. Pixhawk, on the other hand, may be employed as the flight controller to ensure steady and dependable flying.

A serial communication link is one technique to connect Jetson Nano to Pixhawk, in which Jetson Nano transmits orders to Pixhawk through a serial port and Pixhawk gives telemetry data back to Jetson Nano. This communication link allows the Jetson Nano to transmit orders to the Pixhawk, such as waypoint navigation or emergency landing, and the Pixhawk to relay telemetry data back to the Jetson Nano, such as altitude, speed, and GPS position.

Another method for connecting the Jetson Nano and Pixhawk is to utilize the MAVLink protocol, which is a communication protocol used in UAV systems. Jetson Nano can transmit orders to Pixhawk using MAVLink messages, and Pixhawk can also provide telemetry data to Jetson Nano via MAVLink communications.

The combination of the Jetson Nano with the Pixhawk can give a potent mix of AI capabilities and UAV control, enabling for more complicated and sophisticated applications in industries including as agriculture, surveying, and search and rescue.

### 1.3.4. Overview of Functional Requirements

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-d84fd13d-7fff-67f1-9bdc-c71c8fff5313"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"></span></p><br /><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case Title | Description
-- | --
Vertical takeoff | The point where the drone vertical takeoff in the ground
Vertical landing | The point where the drone vertical landing in the ground
Take Command from PX4 | The drone receives commands from the flight control system to start the missions
Send Command to PX4 | The drone receives commands from the flight control system to finish the missions
Capture Frame by Camera | Taking pictures of the environment using the drone's camera
Detect Object | Detects objects in frames and gives their class
Tracking Object | Tracks the identified and defined objects
Move on Path | progress on the given path coordinates
Showing system on simulation | showing the transactions in the simulation environment
Taking frame drone | display drone in frame
Taking Information from PX4 | Using parameters from PX4 flight control system in simulation
Taking path Information from QGroundPlanner | Getting path coordinates from mission planner to show in simulation
Take command from Drone | Getting the current position of the drone from the drone
Send Command to Drone | Sending command to the drone to update the drone's mission
Check Parameters | check all flight data and detect the problem
Sending path information | sending the path coordinates to the drone
Taking path info Qgroundplanner | Taking the path coordinate data to be sent to the drone from the mission planner
Set initial point | Determining the initial point from which the drone will start the mission
Sending coordinate information to PX4 | Sending coordinates to flight control system
Create a path | determining the path in which the drone will perform the mission
Start mission | The drone starts the designated mission
Stop mission | The drone stops the designated mission
Waypoint assumption | waypoints assigned to perform system control on the determined task path
Defining mission in waypoint | move to a new mission on waypoints

</div></b><!--EndFragment-->
</body>
</html>

### 1.3.5. Limitations
This system waits for the start command after the aircraft is positioned.Then, it completes its task by taking action according to the task input and doing what it needs to do. In other words, the aircraft is waiting for a mission input, and cannot decide its mission autonomously.In addition, it is not appropriate to sequentially carry out object tracking and flying tasks between designated points, since these are interdependent tasks, which may cause problems in object detection.There are some cases where this system requires limitations.

Processing Speed: Image processing necessitates a substantial amount of computational power and can be time-consuming, limiting the rate at which data can be processed and evaluated.

Image Quality: The accuracy and reliability of image processing outputs might be affected by the quality of photos taken by the UAV. Bad lighting, camera settings, and camera hardware may all have an effect on the quality of the photographs recorded.

Environmental Conditions: Weather, illumination, and topography may all have an influence on the quality of the photographs recorded and the accuracy of image processing outputs.

Data Storage and Management: Large volumes of data are generated during image processing, which can be challenging to handle and store. The number and complexity of the data might also have an influence on the software's processing speed and performance.

Limited Data Types: UAV VTOL image processing software may have limited capacity to process various types of data, such as thermal or multispectral data.

Accuracy and Precision: The precision and accuracy of image processing outputs are determined by the quality of the data acquired and the algorithms utilized by the program. Mistakes or errors in either might result in erroneous or untrustworthy findings.

User Skill: Image processing using UAV VTOL software necessitates knowledgeable users who are adept at utilizing the program and understanding the findings. Inadequate user expertise can have an influence on the accuracy and dependability of the outcomes.

### 1.3.6. Dependency and Assumptions
* We will assume that this system is used under the following assumptions and dependencies.

* It was flown on a windless day when environmental conditions were favorable.

* Using a temporary place in the simulation environment even if the coordinates on google maps belong to a real place

# 2. Reference
* https://github.com/pixhawk

* IEEE Computer Society. (2009). IEEE Standard for Information Technology—Systems Design— Software Design Descriptions. IEEE. New York: IEEE. IEEE Std 1016
* Sommerville, I. (2016). Software engineering. Boston: Pearson Education Limited

# 3. Specific Requirements
### 3.1.1 Use Case Diagram

![WhatsApp Image 2023-01-06 at 03 54 05](https://user-images.githubusercontent.com/62307840/210909880-ac7814ab-3c3d-45e8-85a0-3092d897faa3.jpeg)


### 3.1.2 Drone Use Case
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-6ff5236f-7fff-aefa-4251-c991f0224a27"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case ID | 1
-- | --
Use Case Name | Send Command to PX4
Precondition | system must be started.
Related Use Cases | -
Postcondition | The information of the drone was successfully transferred to the PX4 side
Main Flow | 1.program started2.PX4 and simulation connected3.PX4 waiting for input to send status of drone(A1)4.The status of the drone is stated
Alternate Flows | <A1A.If no input is entered in the script, the program waits to start and if the input is not continued, the drone sends its current state to the PX4.>

</div></b><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-b9bc25cf-7fff-1192-b9f8-642a810bad42"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case ID | 2
-- | --
Use Case Name | Vertical Takeoff
Precondition | system must be started and input must be entered and engine has been started
Related Use Cases | Send command to Drone, Set initial points,Sending Coordinates Info to PX4
Postcondition | The drone successfully took off and reached the given altitude.
Main Flow | 1.The program is started2.InitialPosition script works3.Engines are running4.Takeoff script works5.Raise to desired height(A1)
Alternate Flows | <A1A.If the flight script runs again after the flight, it rises to a certain height during the vertical take-off and the system checks it. Then it rises to the desired height again..>

</div></b><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-693f4221-7fff-57c3-4d6f-bdf0297eef3f"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case ID | 3
-- | --
Use Case Name | Vertical landing
Precondition | takeoff must have worked
Related Use Cases | Vertical Takeoff
Postcondition | The drone successfully lands vertically in its final position.
Main Flow | 1.Takeoff command works2.Reaches its final position after following the designated path(A1)3.Engines are gradually turned off4.landing takes place and engines are turned off
Alternate Flows | <A1A.If the flight script runs again after the flight, it rises to a certain height during the vertical take-off and the system checks it. Then it rises to the desired height again.>

</div></b><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-61df1bba-7fff-fcda-e2f6-f1acc9cdfad2"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case ID | 4
-- | --
Use Case Name | Move on Path
Precondition | The mission planner must create the mission and give the route to the flight control system.
Related Use Cases | Sending Coordinate Information
Postcondition | Makes a successful flight over the path created with checkpoints
Main Flow | 1.Define the path that you want the drone to follow. This may involve specifying waypoints or other control points along the path.(A1)2.Set up any necessary variables or parameters for the simulation. This may include setting the starting position and orientation of the aerial vehicle, as well as any other parameters that you want to control.
Alternate Flows | <A1A.The longer the path, the more battery consumption will increase, so it can land without completing the path.>

</div><br /></b><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-16e56573-7fff-27fb-77d4-41570e45c589"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case ID | 5
-- | --
Use Case Name | Detect Vehicle
Precondition | vertical takeoff must have worked
Related Use Cases | send command to drone,Captures Frame by Camera
Postcondition | Makes a successful flight over the path created with checkpoints
Main Flow | 1.Define the path that you want the aerial vehicle to follow. This may involve specifying waypoints or other control points along the path.(A1)2.Set up any necessary variables or parameters for the simulation. This may include setting the starting position and orientation of the aerial vehicle, as well as any other parameters that you want to control.
Alternate Flows | <A1A.The longer the path, the more battery consumption will increase, so it can land without completing the path.>

</div></b><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-e57b7e96-7fff-7ad2-6f88-76a564fb4f56"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case ID | 6
-- | --
Use Case Name | Captures Frame by Camera
Precondition | vertical takeoff must have worked
Related Use Cases | -
Postcondition | Makes a successful flight over the path created with checkpoints
Main Flow | 1. Define the path that you want the aerial vehicle to follow. This may involve specifying waypoints or other control points along the path.(A1) 2. Set up any necessary variables or parameters for the simulation. This may include setting the starting position and orientation of the aerial vehicle, as well as any other parameters that you want to control.
Alternate Flows | <A1A. The longer the path, the more battery consumption will increase, so it can land without completing the path.>

</div></b><!--EndFragment-->
</body>
</html>

### 3.2.3.QGroundControl
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-16e56573-7fff-27fb-77d4-41570e45c589"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case ID | 1
-- | --
Use Case Name | Set Initial Point
Precondition | Connect to the flight controller
Related Use Cases | Taking Path Info QGroundPlanner
Postcondition | The home location is the point from which the unmanned vehicles coordinates are measured.
Main Flow | 1. Open the mission Planner Screen 2. Set the home location
Alternate Flows | - 

</div></b><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-16e56573-7fff-27fb-77d4-41570e45c589"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case ID | 2
-- | --
Use Case Name | Waypoint Assignments
Precondition | Connect to the flight controller
Related Use Cases | Taking Path Info QGroundPlanner
Postcondition | The drone will then follow the defined mission path and perform the actions associated with each checkpoint as it reaches them.
Main Flow | 1.To create a waypoints, you will need to add a waypoint to the mission plan. To do this, click on the "Add Waypoint" button in the Mission Planner screen and then click on the map to set the location.2.To set the action for the checkpoint, click on the waypoint in the Mission Planner screen and then click on the "Action" dropdown menu. From here, you can select the desired action or set of actions from the list of available options.(A1)
Alternate Flows | A1< A. It was deemed appropriate to perform a system check after reaching the checkpoints.>

</div></b><!--EndFragment-->
</body>
</html>
<html>
<body>

<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-16e56573-7fff-27fb-77d4-41570e45c589"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case ID | 3
-- | --
Use Case Name | Creating Path
Precondition | Connect to the flight controller
Related Use Cases | Waypoint Assignments
Postcondition | The unmanned vehicle will then follow the defined mission path and perform the actions associated with each checkpoint as it reaches them.
Main Flow | 1.Open the mission Planner Screen2.Set the home location3.Add waypoints(A1)4. Then click on the map to set the location.5.Execute the mission
Alternate Flows | <A1A.If the final position is not given, the drone determines the closest position and starts the mission.>

</div></b><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-16e56573-7fff-27fb-77d4-41570e45c589"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case ID | 4
-- | --
Use Case Name | Sending Coordinate Information to PX4
Precondition | Connect to the flight controller
Related Use Cases |  
Postcondition | Transferring coordinate data to flight control system
Main Flow | QgroundControl connects with PX4 and constantly updates itself
Alternate Flows |  

</div></b><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-16e56573-7fff-27fb-77d4-41570e45c589"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case ID | 5
-- | --
Use Case Name | Defining Mission in Waypoint
Precondition | Waypoint Assumption
Related Use Cases | Sending Coordinate Information to PX4
Postcondition | Mission changes can be defined within defined waypoints
Main Flow | 1.Open the mission Planner Screen2. Open the mission page3. Then click on the map to set the waypoints.4.Defining a new mission
Alternate Flows | -

</div></b><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-16e56573-7fff-27fb-77d4-41570e45c589"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case ID | 6
-- | --
Use Case Name | Start Mission
Precondition | Waypoint Assumption,create a path
Related Use Cases | Sending Coordinate Information to PX4,Vertical Takeoff
Postcondition | If a path task is created with the defined waypoints, the start task command is transmitted to PX4
Main Flow | Click the start mission button
Alternate Flows | -

</div></b><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-16e56573-7fff-27fb-77d4-41570e45c589"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case ID | 7
-- | --
Use Case Name | Stop Mission
Precondition | Start Mission
Related Use Cases | Sending Coordinate Information to PX4,Vertical Landing
Postcondition | If there is an error in the mission, it returns to the initial position with the stop mission button.
Main Flow | 1-Drone move on path mission2-Error occurred in waypoints(A1)3-Click the stop mission button4-The drone landed at its initial point.
Alternate Flows | A1<There may be no error during path but you can still stop the mission>

</div></b><!--EndFragment-->
</body>
</html>

### 3.2.3.PX4
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-03c24961-7fff-64af-9734-0221dd844f42"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case ID | 1
-- | --
Use Case Name | Take Command from Drone
Precondition | The drone must be commanded to the flight control system
Related Use Cases | Send Command to PX4
Postcondition | the status of the drone is transmitted to the flight control system
Main Flow | As long as the drone is operational, it communicates with the PX4
Alternate Flows | -

</div></b><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-8728e05d-7fff-9bbf-ecfa-f58d350e361c"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case ID | 2
-- | --
Use Case Name | Send Command to Drone
Precondition | There must be data changes inside the PX4
Related Use Cases | Take Command to PX4,Sending Coordinate Information to PX4
Postcondition | Mission changes are transmitted to the flight control system
Main Flow | 1-Connects with QgroundPlanner via PX4 udp port2-Changes made in QGroundPlanner are not imported into PX4.
Alternate Flows | -

</div></b><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-1ca2a853-7fff-c369-3c6b-fc05aa4f29a1"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case ID | 3
-- | --
Use Case Name | Check Parameters
Precondition | PX4 detects a mission change and a parameter change, it checks for it.
Related Use Cases | Defining Mission in Waypoint
Postcondition | It is made ready for flight by editing the parameters.
Main Flow | 1-Mission change is detected2-PX4 command comes3-PX4 controls parameters
Alternate Flows | -

</div></b><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-d0c5bba2-7fff-eb90-4ea5-02980584a8a4"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case ID | 4
-- | --
Use Case Name | Sending path information
Precondition | If the PX4 detects the coordinate change, it transmits the coordinates to the drone.
Related Use Cases | Sending Coordinate Information to PX4
Postcondition | The drone moves on the path according to the new coordinates given
Main Flow | 1-Coordinates are arranged via mission planner(A1)2-Changes are transferred to PX4 via port
Alternate Flows | A1<Even if no change is received, communication with PX4 can be established via the port.>

</div></b><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-c4fb5330-7fff-0f1a-3bf6-9c8f0f12a7da"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case ID | 5
-- | --
Use Case Name | Taking Path Info QGroundPlanner
Precondition | Path is created using waypoints
Related Use Cases | Create a path,Sending Coordinate Info PX4
Postcondition | The coordinates and map information of the created path are transferred by the mission planner.
Main Flow | 1-Path is created by assigning waypoints2-Path plan is created3-The path plan is sent to the PX4 flight control system
Alternate Flows | -

</div></b><!--EndFragment-->
</body>
</html>

### 3.2.4. PixHawk
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-6c5e461f-7fff-50c7-ffd4-44c75c49fa62"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case ID | 1
-- | --
Use Case Name | Showing System on Simulation
Precondition | All actors of the system must be running their business
Related Use Cases | All the use cases done by the drone
Postcondition | All movements of the drone are shown in simulation
Main Flow | 1-Selected environment is started from unreal engine(A1)2-The systems are started sequentially and the drone is positioned3-As the commands are entered, the movements of the drone are shown in the simulation.
Alternate Flows | A1<the selected environment can be changed according to the mission>

</div></b><!--EndFragment-->
</body>
</html>

## 3.3. Non-functional Requirements

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-dfa3d84b-7fff-aa45-d385-1ffdc68f330b"><div dir="ltr" style="margin-left:0pt;" align="left">

Requirements | Description
-- | --
Performance | AirSim may need to be able to simulate the flight of aerial vehicles in real-time, or at least at a high enough frame rate to be useful for research and development.
Scalability | AirSim may need to be able to simulate the flight of multiple aerial vehicles at the same time, or be able to handle large numbers of requests for simulations in parallel.
Reliability | AirSim may need to be dependable and able to perform its simulations without errors or failures
Safety | AirSim may need to be designed with safety in mind, particularly if it is being used to test the flight of real aerial vehicles.
Security | AirSim may need to be secure against unauthorized access or tampering.
Maintainability | AirSim may need to be easy to maintain and update over time as new features or improvements are developed.

</div><br /></b>

## 3.4. Functional Modeling (DFD)
### 3.4.1. DFD Diagrams

#### 3.4.1.1 Context Diagram
![WhatsApp Image 2023-01-06 at 04 23 56 (1)](https://user-images.githubusercontent.com/62307840/210910765-1081a0b8-5256-4e45-a315-9263bc1f4e4d.jpeg)
#### 3.4.1.2 DFD Level 1
![WhatsApp Image 2023-01-06 at 04 30 07](https://user-images.githubusercontent.com/62307840/210911297-3d56f90e-7df4-4de8-b809-0e453a2964f5.jpeg)
#### 3.4.1.3 DFD Level 2 For Vertical Takeoff
![WhatsApp Image 2023-01-06 at 04 28 50](https://user-images.githubusercontent.com/62307840/210911421-337dc310-a72c-4d4c-b06c-8fdddff30775.jpeg)
#### 3.4.1.4 DFD Level 2 For Move On Path
![WhatsApp Image 2023-01-06 at 04 30 28](https://user-images.githubusercontent.com/62307840/210911474-9d3157c5-dd9e-4bc4-92d2-652c2324244e.jpeg)
#### 3.4.1.5 DFD Level 2 For Tracking Object
![WhatsApp Image 2023-01-06 at 04 30 47 (1)](https://user-images.githubusercontent.com/62307840/210911523-928c907b-6914-439a-a64d-e4ae88a68053.jpeg)

