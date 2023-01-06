# Abstract
AirSim is a simulation platform developed by Microsoft to test and evaluate autonomous systems, especially drones. Available through the Unreal Engine (v4.27), this simulation platform provides a physically and visually realistic model of the environment, as well as a set of plug-ins that can be used to test the performance and behavior of autonomous systems. Simulates set autonomous flight missions by working simultaneously with mission planner programs such as AirSim, PX4 and QGroundPlanner. As a result, the appropriate simulation environment must be programmed for the autonomous VTOL system, which will work on the simulation, to perform the specified tasks. The aim of this project is to identify objects with the camera of VTOL, which provides autonomous flight, to follow the targets determined from these objects, to provide autonomous flight on the route determined by the mission planning tool.

## Key Words:
AirSim, Object Detection, Object Tracking, Unreal Engine, PX4, QGroundPlanner, VTOL 

# Özet
AirSim, Microsoft tarafından otonom sistemleri, özellikle dronları test etmek ve değerlendirmek için geliştirilmiş bir simülasyon platformudur. Unreal Engine (v4.27) üzerinden kullanıma sunulan bu simülasyon platformu, ortamın fiziksel ve görsel olarak gerçekçi bir modelini sunmanın yanı sıra, otonom sistemlerin performansını ve davranışlarını test etmek için kullanılabilecek bir dizi eklenti içerir. AirSim, PX4 ve QGroundPlanner gibi görev planlayıcı programlarla eş zamanlı çalışarak belirlenen otonom uçuş görevlerini simüle eder. Sonuç olarak, simülasyon üzerinde çalışacak olan otonom VTOL sisteminin, belirlenen görevleri yapması için uygun simülasyon ortamının programlanması gerekir. Bu projenin amacı, otonom uçuş sağlayan VTOL’ün kamerası ile nesneleri tanımlaması, bu nesnelerden belirlenen hedeflerin takip edilmesi, görev planlama aracı ile belirlenen rota üzerinde otonom uçuşunun sağlanmasıdır.
## Anahtar Kelimeler:
AirSim, Nesne Tespit Etmek, Nesne Takibi, Unreal Engine, PX4, QGroundPlanner, VTOL 

# 1. Introduction
## 1.1 Motivation
We are a group of senior computer engineering students who are curious about the process of autonomous flight aircraft from production to take-off. In this project, we wanted to show drone technology on simulation and show object recognition technologies in 3D with an advanced game engine, Unreal Engine. Thanks to Unreal Engine's marketplace, we had the opportunity to run our simulation on multiple environments. We couldn't find many resources on using AirSim, but the topics and posts on GitHub have been very helpful. We set up our system by watching the shared videos and documents.

## 1.2 Problem Statement
One of the issues addressed by the project is the problems that autonomous flying drones may encounter before they reach the working area. When drones complete the production process and go to the field, they encounter real-world problems. In cases where the system features are not stabilized by adequate tests, they may not give the desired results. Appropriate tests should be carried out in the simulation environment so that drones can perform their duties in the most appropriate way and manufacturers can detect potential problems beforehand. In this context, the point that drone technology has reached is at a high level with the great contributions of simulation technologies, which are rapidly becoming widespread and developing today. The leading companies of the aviation industry and the defense industry continue their efforts to expand unmanned aerial vehicles, to shape their tasks in line with the needs in daily use and to diversify their usage areas.

One of the challenges we faced on our project was limited resources. Due to the lack of resources, it was very difficult for us to reach the desired result. Another challenge was the environmental factors used in the simulation. It was difficult for us to find a suitable model to add to the simulation.

## 1.3 Related Work
While researching similar simulation applications, we came across multiple simulation programs applied on drone technologies. One of them is Gazebo. Gazebo is a 3D robot simulator that integrates with ArduPilot, allowing you to build and test robots in a virtual environment. It is a valuable tool for robotics researchers and developers as it allows you to simulate and test your robotics concepts and algorithms before putting them on real hardware. A few images of the Gazebo simulation environment are attached below. Figure [1][2].

Figure [1]
<img width="1392" alt="gazebo" src="https://user-images.githubusercontent.com/62307840/210913850-3e24ea0e-353d-44e8-b766-1d43ba68917e.png"> 
Figure [2]
![px4-first-run](https://user-images.githubusercontent.com/62307840/210913954-9c22d5cc-0056-4d5c-9b80-18f2d0656464.jpg) 

Some advantages of using Gazebo:
* Easy usage and interface
* Open Source for users
* ITL usage with ArduPilot
* Easy learning opportunity with entry-level trainings
Although AirSim and Gazebo are simulation programs that serve the same purpose, augmented physical reality and model quality were the reason we chose AirSim. 
## 1.4 Solution Statement
In this section, we will talk about our methods of solving the problems we mentioned in the Problem Statement section.
First of all, we focused on choosing the simulation program that would best reflect real-world conditions and environments. In this context, we chose AirSim among the simulation programs that we determined as a result of our research. AirSim, co-run with Unreal Engine, was chosen as the team members had game development experience and wanted to use a powerful application for the simulation program.

In order to perform image processing and object identification, which are among our duties, it was decided to work in an environment with enough objects and in real-world conditions. After installing the environments in Unreal Engine, its relationship with AirSim was observed. After downloading the environment packages recommended by AirSim and working in harmony with the Unreal Engine, the most suitable environment to fulfill our job description was selected. Real-time image was obtained on the stage through the camera of the drone placed on the stage. These images were taken from the drone in three different formats: black and white, heat camera and original camera. Various scripts have been written to control the drone's movements. The basic features of the drone were scripted with the take-off-landing, default path (moveOnPath) and object detection scripts.

Using the QGroundControl mission definition program, the drone was enabled to move on the route determined on the real-world map. The drone, which proceeded sequentially to the manually determined points on the map, returned to the take-off point after the path ended. The completion process of the flight route was changed by controlling the settings such as take-off height and flight speed in the mission planning program. With the path determination features in QGroundControl, not only straight routes, but also the ability to complete the region within the selected land with the shift method were simulated. 

YOLOv5 was used for the image processing feature of the simulation. YOLOv5 learned the dataset by processing the images taken from the camera used by AirSim's computer CPU. Obtained images were divided into three groups as train, test and valid. Using this dataset, YOLOv5 framed the cars seen in the photos and learned that they were cars. In this way, it allowed us to perform real-time image processing on the simulation using the trained data set. RoboFlow was used to train the determined data.

# 2. Literature Search
## 2.1 Image Processing
Various techniques have been developed in image processing during the last four to five decades. Most of the
Techniques are developed for enhancing images obtained from unmanned spacecraft, space probes, and military
reconnaissance flights. Because of the easy availability of powerful personnel, image processing systems are becoming increasingly popular.
computers, large-size memory devices, graphics software, etc. Image processing is used in various applications, such as
as:
* Remote Sensing
* Medical Imaging
* Non-destructive Evaluation
* Forensic Studies
* Textiles
* Material Science
* Military
* Film industry
* Document processing
* Graphic arts
* Printing Industry

numbers encoded in a limited amount of bits The adaptability, reproducibility, and retention of original data accuracy are the primary benefits of digital image processing systems. Image processing techniques include:

* Image preprocessing
* Image enhancement
* Image segmentation
* Feature extraction
* Image classification

## 2.2 Target Detection
Researchers in computer vision have achieved significant results by developing deep learning algorithms, technology requirements, and dataset availability. One of the most significant research topics in computer vision is object recognition, and a variety of target identification approaches have recently been created. Because the size of the objects in a scene varies, detecting and recognizing targets at different scales is increasingly crucial. In the process of object identification, small item detection and localization mistakes are tough and fascinating problems. It captures the interest of researchers and motivates them to improve the task performance of airborne object detection and tracking to keep pace with increased human effort and minimize efficiency. Deep detection models were developed to address the challenges associated with broad object detection but have contributed to the success of small object detection at a particular level. To improve the detection performance of targets of different sizes, a multi-scale target detection algorithm that uses multi-scale detection training with modified candidate box screening rules is essential. Various target identification techniques include:

* Computer Vision
* Convolutional Neural Network (CNN)
* YOLO (You Only Look Once)
* Radar Methods
* Information Fusion Methods

## 2.3 Object Tracking
Object tracking is an application of deep learning where the program takes an initial set of object detections, creates a unique identifier for each initial detection, and tracks the detected objects as they move within frames in the video. In short, object tracking is the task of automatically identifying objects in videos and interpreting them as a series of trajectories with high accuracy. There are often instructions around the object to be tracked. For example, a bounding rectangle that tracks an object and tells the user where the object is on the screen. Various object tracking techniques and algorithms are:

* Multiple Object Tracking (MOT)
* General Object Detection
* Single Object Detection
* DeepSORT
* MDNet

## 2.4 Mapping
Mapping provides access to a wide variety of information about the region and has been used since the past. First of all
The photographs required for mapping were obtained using terrestrial methods and later, as technology developed, from the air. The air mapping method uses balloons first, then airplanes, and with emergence it began to be used by UAVs.
UAVs are used in today's technology in many fields. One of these areas is topographic mapping and 3D acquisition.
Combine and model aerial photography and UAVs. This saved map provides access to a lot of information about
Specified fields and planned operations can be performed in much less time and at a lower cost. In general, the steps for mapping with UAV are:

* Flight planning,
* Establishment and measurement of ground control points,
* Flight and obtaining aerial photographs,
* Correcting images by uploading them to the software and obtaining other products and maps.

## 2.5 Flight Simulators
A drone flight simulator is a piece of computer software that simulates the experience of flying a drone in real life. To operate the drone on-screen in a flight simulator, you utilize a controller linked to the computer. In most circumstances, a flight simulator is operated on a Mac or PC, however in other cases, a tablet or smartphone can be used for flight simulation. Most flight simulators will let you choose the type of drone you want to simulate as well as the flying modes you want to practice.

There are two sorts of flight simulator programs available, each designed for a specific purpose. Any drone flight simulator may help you improve your flying abilities, but various ones focus on different aspects of flight.

* The first type aims to assist commercial drone pilots in training and improving their skills in inspections, photography, videography, and other areas.
* The second type, and perhaps the most common, is focused at offering an introduction to or improvement of FPV drone racing abilities.

Some of the most popular flight simulators are:
* Liftoff by Immersion RC
* Gazebo
* Velocidrone
* FPV Freerider App
* DRL Sim 3.0 Drone Racing Simulator
* FPV Air 2
* DJI Drone Simulator
* Zephyr Drone Simulator
* droneSimPro Drone Flight Simulator
* RealFlight RF9.5 Drone Simulator

### 2.5.1 Why Are Flight Simulators Used?
> 2.5.1.1 Enhance Training

Pilots may acquire both fundamental and advanced abilities using modern flight simulators. Most student pilots utilize flight simulation to supplement their flying education, but experienced pilots can benefit as well. Modern flight simulators can provide tailored choices to supplement training for various types of aircraft and ratings. Redbird Flight Simulations, for example, has just built a new full-motion training device outfitted with amphibious Wipaire floats to satisfy the special training needs of floatplane pilots.

> 2.5.1.2 Ensure Proficiency

Great pilots understand the importance of proficiency. Maintaining a high level of proficiency will improve your abilities, eliminate safety concerns, and help you become a better pilot in the long run. Flight simulators allow pilots to train both routine and infrequently utilized abilities at a low cost. Simulator training allows you to hone your abilities in a range of flying scenarios that may be personalized to your unique goals.

> 2.5.1.3 Exercise ATC Communication

Learning the foundations of radio communication can be overwhelming for student pilots, and even experienced pilots may struggle to keep up with the quick speed of ATC communication at times. Fortunately, there are several simulation alternatives available to assist pilots in practicing good radio technique and mastering the ATC communication skills required for safe flight.

> 2.5.1.4 Improve Navigation Skills

Pilots can also use simulation to learn and strengthen their VFR and IFR navigation abilities. If you're traveling across the nation or to an unknown airport, you may utilize a flight simulator to practice flying the route ahead of time. Simulators can also help you practice inputting and performing instrument procedures with onboard navigation devices and equipment.

> 2.5.1.5 Risk Reduction

One of the most major advantages of utilizing flight simulation is the opportunity to practice dealing with in-flight crises and perilous scenarios without the risk of actual harm. In a virtual flight, you have the opportunity to commit mistakes that might be fatal in the "real world." Practicing recognizing, analyzing, and reducing risk via simulation will teach you how to avoid harmful situations in the first place. Overall, flight simulation is a useful tool for practicing emergency procedures in a low-stress situation.

Flight simulation is a valuable tool for pilots of all experience levels, whether it's used to learn something new, maintain skill, or rehearse emergency procedures. Most importantly, simulation training may be enjoyable! Flight simulation is an excellent and economical approach to develop your abilities, improve safety, and enjoy flying without ever leaving the ground on days when you can't go in the air.

### 2.5.2 Gamification of Flight Simulators

Despite all of the technological advances in aviation training accessible today, non-technical abilities continue to play a role in the majority of accidents. In recent years, the International Civil Aviation Organization (ICAO) has advocated for a new training paradigm for crew performance that incorporates all important abilities, both technical and non-technical. Instead of employing standardized training scripts, the content of each training session is tailored to the individual development requirements of each pilot, based on data gathered in both real operations and simulations. Evidence-Based Training is the name given to this methodology. The assessment of non-technical pilot performance in these shifting settings is complicated and heavily dependent on the flight instructor's experience. Aviation employees directly involved in this form of training developed and tested a proof of concept for such an application. The findings indicate that the application of gamification (for flight instructor training in the assessment of pilots' non-technical abilities) is a potential avenue of research. Furthermore, certain ideas from this study might be used as design guides for comparable initiatives.

### 2.5.3 AirSim Flight Simulators

AirSim (Aerial Informatics and Robotics Simulation) is a cross-platform open-source simulator for drones, ground vehicles such as automobiles, and several other items, based on Epic Games' proprietary Unreal Engine 4 as a platform for AI research. It was created by Microsoft and can be used to test deep learning, computer vision, and reinforcement learning algorithms for self-driving cars. This enables the testing of autonomous solutions without concern for real-world consequences.

AirSim includes 12 kilometers of roadways, 20 city blocks, and APIs for retrieving data and controlling cars that are platform agnostic. C++, C#, Python, and Java are among the programming languages that may use the APIs. For physically and aesthetically accurate simulations, AirSim supports hardware-in-the-loop with driving wheels and flight controllers such as the PX4. The platform also supports popular robotic platforms like the Robot Operating System (ROS). It is created as an Unreal plug-in that can be used in any Unreal environment. There is also an experimental release of a Unity plug-in available.


# 3 Summary
## 3.1 Technology Used

We did our development on the Unreal Engine game engine. The reason we prefer Unreal Engine is that it is widely used in game and simulation fields and it is a very powerful game engine. It is sufficient to meet our needs due to the variety of the scene and the fast processing process. It performs the process by compiling with C++ source codes. It can also complete gamification processes using blueprint technology. These factors are also the main reasons why AirSim uses Unreal Engine. Aiming to provide various simulations to its users by using the variety of content of Unreal Engine with its simulation system that can adapt to different environments, AirSim became our favorite among simulation programs due to its low system requirements and the presence of ready-made tools.

By preparing scenes that can work in AirSim Unreal Engine, it offers sufficient content to its users. In addition to the free content that can be downloaded from Unreal Engine's own marketplace, the content in AirSim has also helped us a lot. Not only environment assets, but also vehicles that can be used for simulation are included in AirSim.

We used QGroundController to transfer the job descriptions to our drone. The reason why we use this program is that its interface is useful and it can diversify the job definitions with its path definition contents. The QGroundControl mission definition program is connected to AirSim via the PX4 flight control system. It sends the information defined in the task to the drone through the appropriate ports. QGroundControl was the program we liked the most among the task definition programs, as it allows us to operate on the real world map.

We used YOLOv5 for image processing and object tracking systems. YOLOv5 is a Python library for real-time image processing. We perform object detection by processing the images we obtained with the camera of our drone via Python. We use YOLOv5 in the processing of these images. We separate our images by grouping, then we do the training and we get the trained datasets. We perform the training process of these datasets through RoboFlow. We use our trained dataset to identify the objects it encounters while using our drone in the simulation environment.

# 4. Software Requirements Specification
## 4.1 Introduction
### 4.1.1 Purpose
In this project, our goal is to check the data and operability of the systems used in autonomously developed drone systems in the simulation environment. Since the VTOL to be simulated is a drone, the ability to make vertical landing/take-off on the determined coordinates and tracking/detection of the determined objects are among the basic requirements of the project. However, it should not be forgotten that this is a simulation, even if the project is developed as close to reality. Therefore, it started to be developed by ignoring weather conditions and physical external factors. While doing the project, we design to provide diverse software requirements such as testing and evaluating autonomous control algorithms, such as those used for navigation, localization, and path planning. Developing and training machine learning models for tasks such as object detection and tracking, or image classification. Exploring the behavior and performance of autonomous systems under different conditions and scenarios, such as in different environments or with different sensors and actuators. Analyzing and optimizing the energy consumption and efficiency of autonomous systems. Conducting experiments to understand the impact of autonomous systems on the environment and other stakeholders. This SRS document contains the project requirements and Software Requirements Specification for VTOL Drone to be able to perform certain tasks using AirSim simulation.

### 4.1.2 Scope
The focus of the project is to develop an application that will make the drone perform the specified tasks in a simulation environment.The main purpose of the project is to take off vertically from the determined starting point and create a path between the points desired by the VTOL drone, reach the starting point or another end point after a full autonomous flight on this road and complete the task with a vertical landing.In addition, AirSim has the task of recognizing or following the detected object during flight using the cameras in it.The aircraft needs to use certain software to determine where it wants to fly fully autonomously. These softwares work in parallel with AirSim and provide dynamic adjustment of coordinates. In this project, QGroundControl will be used as the mission planning software. The PX4 flight control system is used to transfer the coordinates selected on the map to the simulation environment and it is aimed to carry out the missions through this control system. Localhost ip addresses need to be matched to enable parallel operation and communication of three different software environments. As a result of this matching, they dynamically write and use the parameters used in the data in the Json files.

## 4.1.3 Project Overview
The autonomous VTOL Drone simulation project is designed to simulate autonomous drone systems. In this project, it is aimed to provide an environment where the planned tasks can be tested before they go into production. We aim to measure the success rate of the drone in the determined missions with various scenarios and to get the closest result of this rate to reality.The IDE, algorithm, and other relevant elements will be briefly discussed in this section. Additionally, crucial topics like User Characteristics and Overview of Functional Requirements will be mentioned, along with some generic phrases that will be utilized throughout the project.

### 4.1.3.1. Product Perspective
Different software environments and algorithms are used in our project: Target detection and target follow algorithms (object tracking methods) will perform an image processing using the cameras inside AirSim. It is aimed to write image processing algorithms on Python. Parameters need to be adjusted in order to make the flight autonomously. PX4 will be used for this. It will be added to the project as an API using the libraries in QGroundControl for dynamically adjusting the parameters. Since the simulation environment runs in Unreal Engine, the setting of the scenarios will be done using the C++ programming language.Various libraries (opencv, Scikit-learn, Keras) and IDEs (PyTorch, PyCharm and Kaggle) will be used to make it fly over the determined coordinates and for image processing algorithms.

### 4.1.3.2. Glossary
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-317a0a4d-7fff-3ed3-e21b-1205f0c0fd92"><div dir="ltr" style="margin-left:0pt;" align="left">

Term | Definition
-- | --
Actor | An actor can be user like a drone.It can be also another software system that interacts with the system
AirSim | AirSim provides a high-fidelity, physics-based simulation of drones, which allows you to test and develop drone applications, such as autonomous flight, in a safe and cost-effective way.
AirSim Python_Client | The AirSim Python client is a set of Python APIs that allows you to interact with the AirSim simulated environment. You can use these APIs to control the behavior of the simulated drone, as well as to retrieve data from the simulated environment, such as images, sensor readings, and pose information.
PX4 | PX4 autopilot, an open source flight control software platform for drones. This allows you to use AirSim to simulate the flight of a drone controlled by a PX4 autopilot.
Unreal Engine | Epic Games created the Unreal Engine gaming engine. It's a great tool for creating video games, but it's also been used to produce other sorts of interactive media, such as architectural visualizations and simulations.
QGroundControl | QGroundControl is ground control station (GCS) software that allows you to monitor and control a drone in flight.
VTOL Drone | AirSim API,  provides a set of methods and properties that allow you to control the drone's movement, orientation, and sensor readings, as well as to retrieve data from the simulated environment.

</div><br /></b>

### 4.1.3.3. User Characteristics
#### 4.1.3.3.1. Drone
In AirSim, you can control the behavior of a simulated drone using the AirSim API. The API provides a set of methods and properties that allow you to control the drone's movement, orientation, and sensor readings, as well as to retrieve data from the simulated environment.The behavior of the drone is given below:

Movement: You can use the moveByVelocity method to move the drone in a certain direction at a specific speed, or the moveToPosition method to move the drone to a specific position in the simulated environment.

Orientation: You can use the rotateToYaw method to rotate the drone to a specific yaw angle, or the rotateByYawRate method to rotate the drone around its vertical axis at a specific rate.

Sensor readings: You can use the getImuData method to retrieve the drone's IMU (inertial measurement unit) readings, such as linear acceleration, angular velocity, and magnetic field strength. You can also use the getLidarData method to retrieve lidar scans from the drone's lidar sensors.

Data from the simulated environment: You can use the getImage method to retrieve images from the drone's cameras, the getGpsLocation method to retrieve the drone's GPS location, and the getPose method to retrieve the drone's position and orientation

#### 4.1.3.3.2. PX4 and QGroundControl
In the context of AirSim, PX4 and QGroundControl can be used to control and monitor simulated drones and other vehicles within the simulator. This can be useful for testing and developing new drone applications and technologies in a simulated environment, without the need for physical hardware.

To use PX4 and QGroundControl with AirSim, it is necessary to install both PX4 and QGroundControl on your computer, and then configure them to communicate with the AirSim simulation. This can typically be done through the QGroundControl interface, by selecting the appropriate connection settings for the simulated vehicle. Once the connection is established, you should be able to control and monitor the simulated vehicle using QGroundControl, as you would with a real-world drone.

### 4.1.3.4. Overview of Functional Requirements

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

### 4.1.3.5. Limitations
This system waits for the start command after the aircraft is positioned.Then, it completes its task by taking action according to the task input and doing what it needs to do. In other words, the aircraft is waiting for a mission input, and cannot decide its mission autonomously.In addition, it is not appropriate to sequentially carry out object tracking and flying tasks between designated points, since these are interdependent tasks, which may cause problems in object detection.There are some cases where this system requires limitations.

Simulation accuracy: While AirSim aims to provide a high degree of realism in its simulations, it is not a perfect representation of the real world. There may be differences in the behavior of the simulated vehicle compared to a real-world counterpart.

Hardware requirements: AirSim simulations can be resource-intensive, and may require a powerful computer to run smoothly.

Limited environments: AirSim currently only includes a limited number of environments for simulation, including urban and rural settings. It does not currently include a wide range of environments such as mountains or forests.

No support for multirotor vehicles: AirSim currently only supports fixed-wing aircraft and ground vehicles, and does not support the simulation of multirotor vehicles such as quadrotors or hexacopters.

Limited support for sensor models: While AirSim includes support for a variety of sensors, it does not currently include support for all sensor types that may be found on real-world vehicles.

### 4.1.3.6. Dependency and Assumptions
* We will assume that this system is used under the following assumptions and dependencies.

* It was flown on a windless day when environmental conditions were favorable.

* Using a temporary place in the simulation environment even if the coordinates on google maps belong to a real place

# 4.2. Reference
* https://microsoft.github.io/AirSim/
* https://github.com/microsoft/AirSim/wiki
* IEEE Computer Society. (2009). IEEE Standard for Information Technology—Systems Design— Software Design Descriptions. IEEE. New York: IEEE. IEEE Std 1016
* Sommerville, I. (2016). Software engineering. Boston: Pearson Education Limited

# 4.3. Specific Requirements
### 4.3.1 Use Case Diagram

![WhatsApp Image 2023-01-06 at 03 54 05](https://user-images.githubusercontent.com/62307840/210909880-ac7814ab-3c3d-45e8-85a0-3092d897faa3.jpeg)


### 4.3.2 Drone Use Case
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

### 4.3.3.QGroundControl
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

### 4.3.4.PX4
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

### 4.3.5.AirSim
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

## 4.4 Non-functional Requirements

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

## 4.4.1 Functional Modeling (DFD)
### 4.4.2 DFD Diagrams

#### 4.4.2.1 Context Diagram
![WhatsApp Image 2023-01-06 at 04 23 56 (1)](https://user-images.githubusercontent.com/62307840/210910765-1081a0b8-5256-4e45-a315-9263bc1f4e4d.jpeg)
#### 4.4.2.2 DFD Level 1
![WhatsApp Image 2023-01-06 at 04 30 07](https://user-images.githubusercontent.com/62307840/210911297-3d56f90e-7df4-4de8-b809-0e453a2964f5.jpeg)
#### 4.4.2.3 DFD Level 2 For Vertical Takeoff
![WhatsApp Image 2023-01-06 at 04 28 50](https://user-images.githubusercontent.com/62307840/210911421-337dc310-a72c-4d4c-b06c-8fdddff30775.jpeg)
#### 4.4.2.4 DFD Level 2 For Move On Path
![WhatsApp Image 2023-01-06 at 04 30 28](https://user-images.githubusercontent.com/62307840/210911474-9d3157c5-dd9e-4bc4-92d2-652c2324244e.jpeg)
#### 4.4.2.5 DFD Level 2 For Tracking Object
![WhatsApp Image 2023-01-06 at 04 30 47 (1)](https://user-images.githubusercontent.com/62307840/210911523-928c907b-6914-439a-a64d-e4ae88a68053.jpeg)

# 5. Software Design Description
## 5.1. Introduction
This Software Design Description Report explains what type of system software should be included in our project. This paper contains the system design for the project and a basic overview of the methodologies employed. We will utilize software methodologies to construct the system in this project. Python will be used to aid us with this software section. Our system, in general, consists of a camera system, a detection system, a classification system, a machine learning system, and an image processing system. For the Camera and Detection system, we will rely on the OpenCV and Dlib libraries. Both object detection and object recognition will be handled by OpenCV. The Scikit-Learn and TensorFlow libraries may be used for the system. We will use AirSim application which is a part of Unreal Engine. Airsim includes PX4 for simulating the UAV VTOL flights.
These strategies will be covered in greater detail in subsequent parts.
### 5.1.1. Aim and Content
This document describes what must be done and how the system may be developed. As a result, the document covers all of the interfaces, diagrams, and interactions that we utilized when developing the project. The goal of our project is to develop a fully autonomous flyable UAV VTOL application that combines image processing and auto route tracker technologies. The use of image processing offers information about the sorts of things. We categorize photos after receiving data from them from processed images. The data collected from photos is used by categorization algorithms, which provide us with new data for detecting new unknown items. Another system of our work area is not only focused on image processing, but also on defining the path on which the UAV will fly. Define flight route is a crucial aspect of autonomous flying. Our system will primarily consist of the following components: • Image processing for describing the type of item • Path defining for flying route • Classification using a Machine Learning Model; and • Vertical takeoff and landing.
### 5.1.2. Terminology, Definition, and Abbreviations

| Terms | Definitions |
|-------|-------------|
| Actor | An actor can be an UAV VTOL. It can be any type of UAV.|
|Python |Python is a famous programming language that is used for using Machine Learning and Deep Learning techniques.|
|Software Requirement Specification (SRS) | A complete explanation of the system's operations, requirements, constraints, and operational circumstances.|
|User | Users can be UAV drivers who will use UAVs, provide us with the dataset taken from their cameras and collect datas for us. |
|Object Detection | Object detection is a computer science technology. Using visual approaches, the computer decides and recognizes what the object is.|
| Scikit-Learn | Scikit-learn is a Python machine learning package that is free source. It provides a uniform interface for several valuable machine learning techniques, including as methods for classification, regression, clustering, and dimensionality reduction.|
|TensorFlow | TensorFlow is an open-source machine learning and artificial intelligence software library. It was created by Google and is used for a variety of tasks such as natural language processing, computer vision, and speech recognition.|
|SDD | A Software Design Description (SDD) is a document that defines how a software system is designed. It often comprises a high-level overview of the system architecture as well as the design of the system's numerous components and modules. |
| Image Processing | Image processing is the alteration of digital pictures via the use of computer algorithms. It encompasses a variety of approaches for improving, analyzing, and manipulating photographs, as well as obtaining usable information from them. |
| Object Tracking | The technique of recognizing and tracking an object or many objects over time in a video stream or picture sequence is known as object tracking. It entails estimating the location, orientation, and other attributes of the object(s) in the photos in real time.|
| OpenCV | OpenCV (Open Source Computer Vision) is a free and open-source collection of image and video processing computer vision and machine learning techniques. It was created by Intel and later distributed under the BSD license. OpenCV includes several tools for image processing, feature recognition and extraction, object detection, and video analysis. |
| Pandas | Pandas is a data manipulation and analysis software package created for the Python computer language. It includes functions for reading and writing data, managing missing values, and performing aggregation and transformation operations, as well as a large range of tools for data management and analysis. |
|Unreal Engine 4| Unreal Engine 4 (UE4) is a powerful set of tools for creating video games and other interactive media. Epic Games created and maintains this sophisticated and extensively used gaming engine. UE4 comes with a plethora of features and tools for developing high-quality visuals, sound, and gameplay, such as a visual scripting system, a physics engine, and support for VR and AR applications.|
|Airsim| AirSim is an open-source, cross-platform simulation platform developed by Microsoft for simulating drone, car, and other robotics systems. It is built on the Unreal Engine 4 (UE4) game engine and is designed to provide a realistic and accurate simulation of various robotics systems.|
|PX4| PX4 is an open-source flight control software platform for unmanned aircraft systems (UAS). It is designed to be modular, portable, and scalable, and it is widely used in a variety of applications, including fixed-wing aircraft, multicopters, and VTOL (vertical take-off and landing) aircraft.|
## 5.2. References
- Autonomous UAV System Development for Payload Dropping Mission. Ghozali S. Hadit, Rivaldy Varianto‡, Bambang Riyanto T.§, Agus Budiyono¤
- Autonomous UAV Path Planning and Estimation. IEEE Robotics & Automation Magazine( Volume: 16, Issue: 2
- An Autonomous UAV System for Video Monitoring of the Quarantine Zones. Dan-Marius DOBREA1, Monica-Claudia DOBREA
- A Survey of Autonomous Control for UAV. 2009 International Conference on Artificial Intelligence and Computational Intelligence
## 5.3. Summary of Document
In this SDD, we endeavored to offer a complete design description of the Autonomous UAV VTOL. As a consequence, we articulated the design statements of our system. In the first section, we provide a quick introduction of our system and describe its key features. The first section was labeled 1.1: Purpose and Scope. Terminology, Definition, and Abbreviations 1.2. In section 1.1 Purpose of this Document, we stated what this document aims to express as well as the scope of this project. 1.2 defines all special terms used in this study. In addition, in the 2. Reference section, we included sources that we utilized when writing this work. Following that, in the fourth section of the system design, we unveiled our system's complete design architecture. It's broken into three parts: Architectural Design (4.1), User Interface Design (4.2), and Requirement Matrix (4.3). We displayed several drawings of our system and detailed the background of the design idea behind the system in 4.1. Architectural Design. The section 4.2 on User Interface Design describes the overall structure of our system. These designs are depicted as figures with brief explanations. In the 5. Requirement Matrix section, we provided a table structure that displays the relationship between components and requirements in the SRS document. For this goal, we established a relationship between system components and requirements by defining which requirement is met by which component. We confirmed that each need is related to the relevant component. As a result, this study provides a comprehensive description of the UAV VTOL system.
## 5.4. System Design
This section of system design comprises the system's architectural design, issue description, and which technologies will be employed in our project, as well as User Interface Design and Hardware Design. It also includes diagrams such as Sequence Diagrams, Activity Diagrams, Data Flow Diagrams, and Class Diagrams.
### 5.4.1. Architectural Design
In this section, we presented the problem, technologies used, and several graphics to provide a greater understanding of our architectural design. As previously indicated, our system will perform three key roles. As a result, we will design an architecture that covers these responsibilities. Figure 1 depicts the fundamental structure of the Autonomous UAV VTOL Simulation.
![WhatsApp Image 2023-01-02 at 04 02 48](https://user-images.githubusercontent.com/62307840/210189137-a3a141a9-8190-4aff-8dc4-8c25fa494c9c.jpeg)
#### 5.4.1.1 Problem Definition 
There are studies on image processing and target detection, which are used in many areas around the world. Simulating drone technology, which is used for purposes such as tracking natural disasters, land controls, separating targeted objects from other objects, is a method used to solve problems that may be encountered. It is necessary to simulate the process in order not to encounter possible disaster scenarios.
#### 5.4.1.2. Technologies Used
All of the software tools that will be used in our system are listed below:
- Image Processing
> Image processing is a term used in the field of computer engineering to describe the use of computer algorithms to conduct image processing on pictures.
- Object Detection
> Object detection is a technique in computer vision that involves employing computer vision algorithms to detect an object in an image.
- Object Tracking
> The technique of recognizing and tracking an object or many objects over time in a video stream or picture sequence is known as object tracking.
- Machine Learning
> In our system, we will utilize Machine Learning Techniques to classify tiredness and detect closed and open eyes. The CNN Inception v3 algorithms will be used. It is the finest choice for picture categorization and object detection. It's envisioned as a database of categorised things.
-Python
> In our system, Python is used for several activities such as image processing, object detection, object tracking, and machine learning.
##### 5.4.1.2.1. Software Requirements Specification
- Python
> Python Version 3.0 or higher
- Libraries
> - OpenCV: The library is utilized to stream video from a camera.
> - Scikit-learn: This package implements machine learning algorithms. (SVM, Clustering, and so forth.)
> - TensorFlow is a framework for implementing machine learning techniques. 
> - NumPy: This library is used to work with arrays and manage large amounts of data.
- Operating System
> - WSL ( Windows Subsystem for Linux ) 
> - Windows
##### 5.4.1.2.2. Hardware Requirements Specification
> - Computer
#### 5.4.1.3. Data Flow Diagram
#### 5.4.1.3.1 Context Diagram
![WhatsApp Image 2023-01-06 at 04 23 56 (1)](https://user-images.githubusercontent.com/62307840/210910765-1081a0b8-5256-4e45-a315-9263bc1f4e4d.jpeg)
#### 5.4.1.3.2 DFD Level 1
![WhatsApp Image 2023-01-06 at 04 30 07](https://user-images.githubusercontent.com/62307840/210911297-3d56f90e-7df4-4de8-b809-0e453a2964f5.jpeg)
#### 5.4.1.3.3 DFD Level 2 For Vertical Takeoff
![WhatsApp Image 2023-01-06 at 04 28 50](https://user-images.githubusercontent.com/62307840/210911421-337dc310-a72c-4d4c-b06c-8fdddff30775.jpeg)
#### 5.4.1.3.4 DFD Level 2 For Move On Path
![WhatsApp Image 2023-01-06 at 04 30 28](https://user-images.githubusercontent.com/62307840/210911474-9d3157c5-dd9e-4bc4-92d2-652c2324244e.jpeg)
#### 5.4.1.3.5 DFD Level 2 For Tracking Object
![WhatsApp Image 2023-01-06 at 04 30 47 (1)](https://user-images.githubusercontent.com/62307840/210911523-928c907b-6914-439a-a64d-e4ae88a68053.jpeg)



#### 5.4.1.4. Activity Diagram
![Activity](https://user-images.githubusercontent.com/62307840/210918249-f10b6f99-679c-4953-a285-24e1b2761494.png)
#### 5.4.1.5. Class Diagram
![WhatsApp Image 2023-01-06 at 05 45 00](https://user-images.githubusercontent.com/62307840/210920135-029f1088-0fa2-461e-8a0c-a3d80e9a19eb.jpeg)
### 5.4.1.6. Sequence Diagram
>- Sequence Diagram for Detection and Tracking Vehicle
![WhatsApp Image 2023-01-02 at 05 16 45](https://user-images.githubusercontent.com/62307840/210191067-8af2f3b5-c54e-4cdd-984c-548a0c3628c6.jpeg)
>- Sequence Diagram for MoveOnPath
![WhatsApp Image 2023-01-02 at 05 16 45 (1)](https://user-images.githubusercontent.com/62307840/210191100-4c43ea0f-3434-45ad-ba25-1403d4eff2ed.jpeg)

### 5.4.2. User Interface Design
#### 5.4.2.1 Object Detection User Interface
![val_batch0_labels](https://user-images.githubusercontent.com/62307840/210923592-6a47e7c7-b55f-4413-86e9-06df77a7328f.jpg)
#### 5.4.2.2 Takeoff Landing User Interface
![WhatsApp Image 2023-01-02 at 05 19 18 (1)](https://user-images.githubusercontent.com/62307840/210191196-d755150a-ef8f-4dba-b4ac-7081e8b7a7f2.jpeg)
#### 5.4.2.3 Move On Path User Interface
![WhatsApp Image 2023-01-02 at 05 19 18 (2)](https://user-images.githubusercontent.com/62307840/210191213-6515204a-b022-4e7a-a60f-dfb23c7bb49d.jpeg)
#### 5.4.2.4 All Setup of System 
![Media Player 6 01 2023 06_19_58](https://user-images.githubusercontent.com/62307840/210923400-5d06b2b8-30a6-4427-a278-06785c97d0c1.png)


# 6. References
* Pix2Pix-Based Monocular Depth Estimation for Drones with Optical Flow on AirSim Tomoyasu Shimada,Hiroki Nishikawa.
* Near Real-Time Detection of Poachers from Drones in AirSim Elizabeth Bondi, Ashish Kapoor, Debadeepta Dey, James Piavis,nShital Shah, Robert Hannaford, Arvind Iyer, Lucas Joppa, Milind Tambe.
* AirSim: High-Fidelity Visual and Physical Simulation for Autonomous Vehicles Shital Shah, Debadeepta Dey, Chris Lovett, Ashish Kapoor.

# 7. Work Plan
The image below shows our work plan describing the project completion tasks. During the project, we took care to distribute the work equally. We marked the completion of the process on the table.

![wp](https://user-images.githubusercontent.com/62307840/210923003-a25910e6-ceb0-4a45-984b-82993a237e6c.png)








