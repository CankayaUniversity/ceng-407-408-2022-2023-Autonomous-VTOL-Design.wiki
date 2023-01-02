# 1. Introduction
A drone simulator called AirSim was created using the Unreal Engine. It is open-source, cross-platform, and supports hardware-in-the-loop with PX4 for physically and aesthetically accurate simulations, as well as software-in-the-loop simulation with well-known flight controllers like PX4 & ArduPilot. It is created as a plugin for Unreal that can be inserted into any Unreal setting.

In order to test out deep learning, computer vision, and reinforcement learning algorithms for autonomous cars, it has developed AirSim as a platform for AI research. In order to accomplish this, AirSim additionally makes available platform-independent APIs for data retrieval and vehicle control.

## 1.1. Purpose
In this project, our goal is to check the data and operability of the systems used in autonomously developed drone systems in the simulation environment. Since the VTOL to be simulated is a drone, the ability to make vertical landing/take-off on the determined coordinates and tracking/detection of the determined objects are among the basic requirements of the project. However, it should not be forgotten that this is a simulation, even if the project is developed as close to reality. Therefore, it started to be developed by ignoring weather conditions and physical external factors.While doing the project, we design to provide diverse software requirements such as testing and evaluating autonomous control algorithms, such as those used for navigation, localization, and path planning.Developing and training machine learning models for tasks such as object detection and tracking, or image classification.Exploring the behavior and performance of autonomous systems under different conditions and scenarios, such as in different environments or with different sensors and actuators.Analyzing and optimizing the energy consumption and efficiency of autonomous systems.Conducting experiments to understand the impact of autonomous systems on the environment and other stakeholders.This SRS document contains the project requirements and Software Requirements Specification for VTOL Drone to be able to perform certain tasks using AirSim simulation.

## 1.2. Scope
The focus of the project is to develop an application that will make the drone perform the specified tasks in a simulation environment.The main purpose of the project is to take off vertically from the determined starting point and create a path between the points desired by the VTOL drone, reach the starting point or another end point after a full autonomous flight on this road and complete the task with a vertical landing.In addition, AirSim has the task of recognizing or following the detected object during flight using the cameras in it.The aircraft needs to use certain software to determine where it wants to fly fully autonomously. These softwares work in parallel with AirSim and provide dynamic adjustment of coordinates. In this project, QGroundControl will be used as the mission planning software. The PX4 flight control system is used to transfer the coordinates selected on the map to the simulation environment and it is aimed to carry out the missions through this control system. Localhost ip addresses need to be matched to enable parallel operation and communication of three different software environments. As a result of this matching, they dynamically write and use the parameters used in the data in the json files.

## 1.3. Project Overview
The autonomous VTOL Drone simulation project is designed to simulate autonomous drone systems. In this project, it is aimed to provide an environment where the planned tasks can be tested before they go into production. We aim to measure the success rate of the drone in the determined missions with various scenarios and to get the closest result of this rate to reality.The IDE, algorithm, and other relevant elements will be briefly discussed in this section. Additionally, crucial topics like User Characteristics and Overview of Functional Requirements will be mentioned, along with some generic phrases that will be utilized throughout the project.

### 1.3.1. Product Perspective
Different software environments and algorithms are used in our project: Target detection and target follow algorithms (object tracking methods) will perform an image processing using the cameras inside AirSim. It is aimed to write image processing algorithms on Python. Parameters need to be adjusted in order to make the flight autonomously. PX4 will be used for this. It will be added to the project as an API using the libraries in QGroundControl for dynamically adjusting the parameters. Since the simulation environment runs in Unreal Engine, the setting of the scenarios will be done using the C++ programming language.Various libraries (opencv, Scikit-learn, Keras) and IDEs (PyTorch, PyCharm and Kaggle) will be used to make it fly over the determined coordinates and for image processing algorithms.

### 1.3.2. Glossary
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-317a0a4d-7fff-3ed3-e21b-1205f0c0fd92"><div dir="ltr" style="margin-left:0pt;" align="left">

Term | Definition
-- | --
Actor | An actor can be user like a drone.It can be also another software system that interacts with the system
AirSim | AirSim provides a high-fidelity, physics-based simulation of drones, which allows you to test and develop drone applications, such as autonomous flight, in a safe and cost-effective way.
AirSim Python_Client | The AirSim Python client is a set of Python APIs that allows you to interact with the AirSim simulated environment. You can use these APIs to control the behavior of the simulated drone, as well as to retrieve data from the simulated environment, such as images, sensor readings, and pose information.
PX4 | PX4 autopilot, an open source flight control software platform for drones. This allows you to use AirSim to simulate the flight of a drone controlled by a PX4 autopilot.
QGroundControl | QGroundControl is ground control station (GCS) software that allows you to monitor and control a drone in flight.
VTOL Drone | AirSim API,  provides a set of methods and properties that allow you to control the drone's movement, orientation, and sensor readings, as well as to retrieve data from the simulated environment.

</div><br /></b>

### 1.3.3. User Characteristics
#### 1.3.3.1. Drone
In AirSim, you can control the behavior of a simulated drone using the AirSim API. The API provides a set of methods and properties that allow you to control the drone's movement, orientation, and sensor readings, as well as to retrieve data from the simulated environment.The behavior of the drone is given below:

Movement: You can use the moveByVelocity method to move the drone in a certain direction at a specific speed, or the moveToPosition method to move the drone to a specific position in the simulated environment.

Orientation: You can use the rotateToYaw method to rotate the drone to a specific yaw angle, or the rotateByYawRate method to rotate the drone around its vertical axis at a specific rate.

Sensor readings: You can use the getImuData method to retrieve the drone's IMU (inertial measurement unit) readings, such as linear acceleration, angular velocity, and magnetic field strength. You can also use the getLidarData method to retrieve lidar scans from the drone's lidar sensors.

Data from the simulated environment: You can use the getImage method to retrieve images from the drone's cameras, the getGpsLocation method to retrieve the drone's GPS location, and the getPose method to retrieve the drone's position and orientation

#### 1.3.3.2. PX4 and QGroundControl
In the context of AirSim, PX4 and QGroundControl can be used to control and monitor simulated drones and other vehicles within the simulator. This can be useful for testing and developing new drone applications and technologies in a simulated environment, without the need for physical hardware.

To use PX4 and QGroundControl with AirSim, it is necessary to install both PX4 and QGroundControl on your computer, and then configure them to communicate with the AirSim simulation. This can typically be done through the QGroundControl interface, by selecting the appropriate connection settings for the simulated vehicle. Once the connection is established, you should be able to control and monitor the simulated vehicle using QGroundControl, as you would with a real-world drone.

### 1.3.4. Overview of Functional Requirements
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-d8d18b16-7fff-b3f5-8a07-117eb5b186cc"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case Title | Description
-- | --
Determining the initial coordinate | The point where the drone takes off in the coordinate plane
Checkpoints assignment | It assigns points between the points to be visited autonomously on the map and provides system control over these points.
Creating a path | It creates a path to the desired point by combining the checkpoints.
Vertical landing | Vertical landing at the specified point
vertical take off | landing vertically at the specified point
Detecting vehicles | After the test flight, the locations of the vehicles are determined in the form of coordinates.
Tracking of vehicles | Tracking of the determined vehicle after detection of vehicles

</div></b>

### 1.3.5. Limitations
This system waits for the start command after the aircraft is positioned.Then, it completes its task by taking action according to the task input and doing what it needs to do. In other words, the aircraft is waiting for a mission input, and cannot decide its mission autonomously.In addition, it is not appropriate to sequentially carry out object tracking and flying tasks between designated points, since these are interdependent tasks, which may cause problems in object detection.There are some cases where this system requires limitations.

Simulation accuracy: While AirSim aims to provide a high degree of realism in its simulations, it is not a perfect representation of the real world. There may be differences in the behavior of the simulated vehicle compared to a real-world counterpart.

Hardware requirements: AirSim simulations can be resource-intensive, and may require a powerful computer to run smoothly.

Limited environments: AirSim currently only includes a limited number of environments for simulation, including urban and rural settings. It does not currently include a wide range of environments such as mountains or forests.

No support for multirotor vehicles: AirSim currently only supports fixed-wing aircraft and ground vehicles, and does not support the simulation of multirotor vehicles such as quadrotors or hexacopters.

Limited support for sensor models: While AirSim includes support for a variety of sensors, it does not currently include support for all sensor types that may be found on real-world vehicles.

### 1.3.6. Dependency and Assumptions
* We will assume that this system is used under the following assumptions and dependencies.

* It was flown on a windless day when environmental conditions were favorable.

* Using a temporary place in the simulation environment even if the coordinates on google maps belong to a real place

# 2. Reference
* https://microsoft.github.io/AirSim/
* https://github.com/microsoft/AirSim/wiki

# 3. Specific Requirements
### 3.1.1 Use Case Diagram

<img width="705" alt="Screen Shot 2023-01-01 at 03 42 46" src="https://user-images.githubusercontent.com/74077500/210179866-f253fb18-ced9-4a0a-ad2f-ec9e575fdb1b.png">

### 3.1.2. Drone Use Cases
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-ff99c655-7fff-75b1-4ad7-556246a0e037"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case ID | 1
-- | --
Use Case Name | Set Initial Coordinates
Precondition | system must be started and input must be entered
Related Use Cases | Coordinates Settings
Postcondition | the drone is successfully positioned at the first coordinate
Main Flow | 1.The program is started2.initialPosition script works3.script takes initial position from user as input (A1)4.the drone is positioned
Alternate Flows | <A1A.If no input is entered in the script, the program waits to be started and if it continues not, the aircraft starts the program in the most suitable coordinate.>

</div><br /></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-b7358b5e-7fff-981a-e21a-842468571448"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case ID | 2
-- | --
Use Case Name | Vertical Takeoff
Precondition | system must be started and input must be entered and engine has been started
Related Use Cases | InitialCoordinates
Postcondition | The drone successfully took off and reached the given altitude.
Main Flow | 1.The program is started2.InitialPosition script works3.Engines are running4.Takeoff script works5.Raise to desired height(A1)
Alternate Flows | <A1A.If the flight script runs again after the flight, it rises to a certain height during the vertical take-off and the system checks it. Then it rises to the desired height again..>

</div><br /></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-6283a70c-7fff-c465-7497-68e0637991cf"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case ID | 3
-- | --
Use Case Name | Vertical landing
Precondition | takeoff script must have worked
Related Use Cases | Vertical Takeoff
Postcondition | The drone successfully lands vertically in its final position.
Main Flow | 1.Takeoff command works2.Reaches its final position after following the designated path(A1)3.Engines are gradually turned off4.landing takes place and engines are turned off
Alternate Flows | <A1A.If the flight script runs again after the flight, it rises to a certain height during the vertical take-off and the system checks it. Then it rises to the desired height again.>

</div><br /></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-71f63f43-7fff-181d-a609-d7e02c203059"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case ID | 4
-- | --
Use Case Name | MoveOnPath
Precondition | takeoff script must have worked
Related Use Cases | -
Postcondition | Makes a successful flight over the path created with checkpoints
Main Flow | 1.Define the path that you want the aerial vehicle to follow. This may involve specifying waypoints or other control points along the path.(A1)2.Set up any necessary variables or parameters for the simulation. This may include setting the starting position and orientation of the aerial vehicle, as well as any other parameters that you want to control.
Alternate Flows | <A1A.The longer the path, the more battery consumption will increase, so it can land without completing the path.>

</div><br /></b>

### 3.2.1. QGroundControl

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-e9f0b3b0-7fff-6a9f-d50c-9d75094fa196"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case ID | 1
-- | --
Use Case Name | Coordinates Settings
Precondition | Connect to the flight controller
Related Use Cases | -
Postcondition | The home location is the point from which the unmanned vehicles coordinates are measured.
Main Flow | 1.Open the mission Planner Screen2.Set the home location3.Add waypoints4.Set the altitude for each waypoints
Alternate Flows | -

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-aefd6de6-7fff-994f-9ba8-7772d3df69aa"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case ID | 2
-- | --
Use Case Name | Checkpoints Assignments
Precondition | Connect to the flight controller
Related Use Cases | Coordinates Settings
Postcondition | The unmanned vehicle will then follow the defined mission path and perform the actions associated with each checkpoint as it reaches them.
Main Flow | 1.To create a checkpoint, you will need to add a waypoint to the mission plan. To do this, click on the "Add Waypoint" button in the Mission Planner screen and then click on the map to set the location.2.To set the action for the checkpoint, click on the waypoint in the Mission Planner screen and then click on the "Action" dropdown menu. From here, you can select the desired action or set of actions from the list of available options.(A1)
Alternate Flows | A1<A.It was deemed appropriate to perform a system check after reaching the checkpoints.>

</div><br /></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-caa06676-7fff-c844-68d6-a005c60c796e"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case ID | 3
-- | --
Use Case Name | Creating Path
Precondition | Connect to the flight controller
Related Use Cases | Checkpoints Assignments
Postcondition | The unmanned vehicle will then follow the defined mission path and perform the actions associated with each checkpoint as it reaches them.
Main Flow | 1.Open the mission Planner Screen2.Set the home location3.Add waypoints(A1)4. Then click on the map to set the location.5.Execute the mission
Alternate Flows | <A1A.If the final position is not given, the drone determines the closest position and starts the mission.>

</div><br /></b>

### 3.2.2. PX4

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-c5e16f11-7fff-2e7c-950f-ee5f55aa2558"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case ID | 1
-- | --
Use Case Name | Tracking Vehicle
Precondition | The vehicle to be tracked must be detected
Related Use Cases | Detect Vehicle,Captures Frame
Postcondition | It adjusts its own parameters according to the speed of the vehicle and follows the vehicle.
Main Flow | 1.Taking images of the object to be tracked2.Verifying whether the vehicle is the same as the captured images3.The possible movements of the vehicle are extracted according to the outputs of the model.(A1)4. Follows the vehicle and continues the task
Alternate Flows | <A1A.If the movements of the vehicle to be followed are irregular, it follows the vehicle in a way that does not lose it so that the model can work correctly.>

</div><br /></b>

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

<img width="610" alt="Screen Shot 2023-01-01 at 20 17 23" src="https://user-images.githubusercontent.com/74077500/210180527-0e465e29-c65e-4d56-aec4-02f501677528.png">
</div><br /></b>
<img width="673" alt="Screen Shot 2023-01-01 at 20 17 48" src="https://user-images.githubusercontent.com/74077500/210180592-45f8271e-657d-4aeb-90e4-ae7e3cd907e0.png">
</div><br /></b>
<img width="636" alt="Screen Shot 2023-01-01 at 20 18 07" src="https://user-images.githubusercontent.com/74077500/210180593-e0294ac5-3efd-4329-a1c0-f76556e9f107.png">
</div><br /></b>
<img width="616" alt="Screen Shot 2023-01-01 at 20 18 32" src="https://user-images.githubusercontent.com/74077500/210180604-457844b9-523d-4c38-9a92-e19f1a991dba.png">
</div><br /></b>
<img width="468" alt="Screen Shot 2023-01-01 at 20 18 50" src="https://user-images.githubusercontent.com/74077500/210180611-cae9b7c1-860e-4c75-bd6d-b323f10bbc7c.png">
</div><br /></b>
<img width="663" alt="Screen Shot 2023-01-01 at 20 19 22" src="https://user-images.githubusercontent.com/74077500/210180618-2f730db1-ffee-4b04-ab5d-07f621b19f70.png">
