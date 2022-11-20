# **Contents**
## **Abstract**
Autonomous VTOL Design is a multidicipline project that aims to full autonomuos flight, image processing by acquiring the information necessary for object identification, tracking of the identified object at the specified level and speed and patrol on designated routes. It aims to develop the aircraft through the simulator so that it can complete certain tasks fully autonomously. Among the reasons for using VTOL in this design, there are items such as adapting to environmental conditions, not having any difficulties during landing and take-off from the ground, high resolution image capture and processing of these images, high speed and ease of use. Today, there are many examples related to the widespread use of vtol with autonomous flight system and the breadth of usage areas. VTOL is used to ensure the safety of human life in situations that occur as a result of natural disasters such as forest fire, flood, earthquake, landslide. It helps to create solutions for disaster-related problems such as real-time information transfer, photographing the regional situation, and determining the number of people. Also it can escort ships by military purposes and give feedback from military area, such as soldier number, types of using military weapons and vehicles, number of wounded civils and soldiers and more. 

***


## **Introduction**
Today, the prevalence of the use of autonomous vehicles in various fields is increasing rapidly. Desiring to reduce human-induced errors in areas such as health, education, war, sustainable operation model and completion of objectives as soon as possible are just a few of the reasons for the widespread use of autonomous vehicles. The use of autonomous vehicles can be classified as air, land and sea. VTOL designs are based on the unmanned aerial vehicle principle and the use of autonomous vehicles in the air. 
The aim of this project is to develop an unmanned aerial vehicle, to design a system that performs vertical landing and take-off mechanics automatically, enables object recognition with image processing feature and follows this object with determined speed and distance criteria.

***


## **VTOL**
### **What is VTOL?**
A vertical takeoff and landing (VTOL) aircraft is a vehicle that can depart, hover and land vertically. This includes fixed-wing aircrafts with the ability to take off and touch down vertically as well as helicopters or other aircraft with powered rotors.
VTOL aircrafts' ability to take off and land vertically as well as hover, fly slowly and land in small spaces distinguishes it from the conventional aircraft. 

### **What are VTOL used for?**
**1. Health**

> UAV VTOL technology can help the health industry improve care delivery and safety with
> regards to rapid delivery of vaccines, medications and other health supplies to areas where they are needed in time
> preventing an outburst of deadly communicable illnesses. It is useful in providing fast and safe transportation of sick and injured people to health institutions.

**2. Education**

> Today, departments providing training in the fields of aviation, machinery, electricity and software in universities widely use drone and VTOL vehicle technologies to use the data they test in real-time simulations and to test possible new situations. The fact that the vehicles used are exposed to different external factors in real airspaces or simulation environments makes the experiences of the students more realistic and reliable.

**3. Delivery**

> In order to meet the rapid growth of the world population and to meet the increasing personal needs, many organizations from the past to the present have preferred different ways to deliver their products to their customers around the world. The use of UAV VTOLs and drones for delivery has often become the preferred choice to ensure fast and reliable delivery and reduce cost.


### **Included Systems to VTOL**

There are many systems included to  UAV VTOL such as image processing, target detection, object tracking, mapping, autonomous landing and taking of, patrolling and autonomous flight.


### **1. Image Processing**

### History of Image Processing

Many of the techniques of digital image processing, or digital picture processing as it often was called, were developed in the 1960s, at Bell Laboratories, the Jet Propulsion Laboratory, Massachusetts Institute of Technology, University of Maryland, and a few other research facilities, with application to satellite imagery, wire-photo standards conversion, medical imaging, videophone, character recognition, and photograph enhancement. The purpose of early image processing was to improve the quality of the image. It was aimed for human beings to improve the visual effect of people. In image processing, the input is a low-quality image, and the output is an image with improved quality. Common image processing include image enhancement, restoration, encoding, and compression. The first successful application was the American Jet Propulsion Laboratory (JPL). They used image processing techniques such as geometric correction, gradation transformation, noise removal, etc. on the thousands of lunar photos sent back by the Space Detector Ranger 7 in 1964, taking into account the position of the sun and the environment of the moon. The impact of the successful mapping of the moon's surface map by the computer has been a huge success. Later, more complex image processing was performed on the nearly 100,000 photos sent back by the spacecraft, so that the topographic map, color map and panoramic mosaic of the moon were obtained, which achieved extraordinary results and laid a solid foundation for human landing on the moon.

The cost of processing was fairly high, however, with the computing equipment of that era. That changed in the 1970s, when digital image processing proliferated as cheaper computers and dedicated hardware became available. This led to images being processed in real-time, for some dedicated problems such as television standards conversion. As general-purpose computers became faster, they started to take over the role of dedicated hardware for all but the most specialized and computer-intensive operations. With the fast computers and signal processors available in the 2000s, digital image processing has become the most common form of image processing, and is generally used because it is not only the most versatile method, but also the cheapest.

### Techniques of Image Processing

Various techniques have been developed in Image Processing during the last four to five decades. Most of the
techniques are developed for enhancing images obtained from unmanned spacecrafts, space probes and military
reconnaissance flights. Image Processing systems are becoming popular due to easy availability of powerful personnel
computers, large size memory devices, graphics software etc. Image Processing is used in various applications such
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

numbers represented by a finite number of bits. The principle advantage of Digital Image Processing methods is its
versatility, repeatability and the preservation of original data precision. The various Image Processing techniques are:
* Image preprocessing
* Image enhancement
* Image segmentation
* Feature extraction
* Image classification




### **2. Target Detection**

The researchers have remarkable achievements in Computer vision due to its developments in deep learning algorithms, hardware requirements, and the obtainability of datasets. Notably, object detection is one of the most important research directions in computer vision and large numbers of target detection techniques have recently been developed. Because, the targets in a scene vary in size, it’s more critical to detect and recognize them at
varied scales. Small object detection and localization error are a hard and exciting challenge in the task of object identification that has attracted the interest of researchers, motivating them to enhance task performance in aerial object recognition and tracking to minimize human effort with increased efficiency. Although deep detection models were designed to handle challenges connected to broad object detection, they nonetheless contribute to the success of small object detection on a specific level. To improve the detection performance of targets with different sizes, a multi-scale target detection algorithm is essential using multi-scale detection training, with changing the screening rules of the candidate box. The various target identification techniques are:

* Computer Vision
* Convolutional Neural Network (CNN)
* YOLO (You Only Look Once)
* Radar Methods
* Information Fusion Methods

### **3. Object Tracking**

Object tracking is an application of deep learning where the program takes an initial set of object detections and develops a unique identification for each of the initial detections and then tracks the detected objects as they move around frames in a video. In other words, object tracking is the task of automatically identifying objects in a video and interpreting them as a set of trajectories with high accuracy. Often, there’s an indication around the object being tracked, for example, a surrounding square that follows the object, showing the user where the object is on the screen. The various object tracking techniques and algorithms are:

* Multiple Object Tracking (MOT)
* General Object Detection
* Single Object Detection
* DeepSORT
* MDNet

### **4. Mapping**


Mapping a region provides access to different information about that region and has been used since the past. First of all, the
photographs required for mapping were obtained by terrestrial methods, and then they were obtained from the air with the development of technology. In the aerial mapping methods, balloons were used initially, and then airplanes, and with the emergence
of UAVs, they started to be used.
UAVs are used in many areas in today's technology. One of these areas is the acquisition of the terrain map and three-dimensional
models by combining the images obtained from the air with the UAV. This map obtained provides access to a lot of information about
the field displayed and the planned operations can be done in a much shorter time and with less cost. Generally, the stages in mapping with İHA are as follows;

* Flight planning,
* Establishment and measurement of ground control points,
* Flight and obtaining aerial photographs,
* Correcting images by uploading them to the software and obtaining other products and maps.


### **Types of VTOL**

* Tilt Wing Rotor VTOL
* Tiltrotor VTOL
* Tilting ducted fan VTOL
* Tilt jet VTOL
* Aerodyne VTOL
* Thrust vector-controlled VTOL

> **1. Tilt Wing Rotor VTOL**

Tilt wing rotor aircraft is a type of VTOL as it takes-off and land vertically. It has a horizontal wing for conventional forward flight and it rotates during vertical take-off and landing. These types of aircraft utilize the power of the engine more efficiently in lifting the aircraft but they have less hovering capacity and more susceptible to wind gusts as it has a large area to interact with air during its forward flight.


> **2. Tiltrotor VTOL**

In this type of VTOL, the propeller remains vertical during the take-off and landing like a helicopter but as the speed of aircraft increases the propellers aligns themselves in the forward direction and provide a forward motion thrust. These aircraft are different from tilt-wing aircraft because in this VTOL the only rotor rotates instead of the whole wing.

> **3. Tilting ducted fan VTOL**

In this type of VTOL there are annular-shaped ductswhich accommodate the rotors. These types of VTOL exhibit high cruise speed and high hovering efficiency.

> **4. Tilt jet VTOL**

This type of VTOL configuration is similar to the tilt-rotor as it has jet engines on both corners of the horizontal wing which can move from vertical to
the horizontal position. These types of aircraft can easily perform VTOL action.

> **5. Aerodyne VTOL**

It is the first wingless vertical take-off and landing aircraft. In this configuration, there is a ducted rotor which generates the thrust and lift or both for the flight. In the rear part, it has a conventional tail for forwarding flight.

> **6. Thrust vector-controlled VTOL**

In this VTOL aircraft vectoring is used to develop a vertical take-off and landing thrust. Vectoring is a phenomenon which is utilized to change the direction of thrust. Now, this vectoring is used in fighter jets also. 

***

## **Flight Simulators**
### **What Is Flight Simulator?**

A drone flight simulator is a computer-based software designed to replicate the experience of flying a drone in real life. In a flight simulator, you use a controller connected to the computer in order to control the drone on-screen. In most cases, you run a flight simulator on a Mac or PC, although in some cases you can use a tablet or smartphone for your flight simulation. Most flight simulators will allow you to select the type of drone you are simulating, and choose flight modes based on the skills you want to develop. 

There are two main different types of flight simulator programs out there, intended for different purposes. Any drone flight simulator can help you improve your flying, but different ones target different types of flight skills. 

* The first type aims to help train commercial drone pilots and improve their skills with inspections, photography, videography, etc. 
* The second type, and these are probably the most plentiful, are aimed at providing an introduction to or improving FPV drone racing skills.

Some of the most popular flight simulators are:
* Liftoff by Immersion RC
* Velocidrone
* FPV Freerider App
* DRL Sim 3.0 Drone Racing Simulator
* FPV Air 2
* DJI Drone Simulator
* Zephyr Drone Simulator
* droneSimPro Drone Flight Simulator
* RealFlight RF9.5 Drone Simulator

### **Why Are Flight Simulators Used?**

> ### Enhance Training

Modern flight simulators make it possible for pilots to learn both basic and advanced skills. Most student pilots use flight simulation to enhance their flying lessons, but experienced pilots can benefit from simulation training, too. Today’s modern flight simulators now offer customized options to augment training for different types of aircraft and ratings. For example, Redbird Flight Simulations recently developed a new full-motion training device equipped with amphibious Wipaire floats designed to address the unique training requirements for floatplane pilots.

> ### Maintain Proficiency

Great pilots know the value of proficiency. Maintaining a high level of proficiency will strengthen your skills, reduce safety risks, and ultimately help you become a better pilot. Flight simulators provide a cost-effective way for pilots to practice both routine and rarely-used skills. With simulator training, you can refine your skills in a variety of different flight scenarios that can be tailored to your specific goals.

> ### Practice ATC Communication

Learning the fundamentals of radio communication can be intimidating for student pilots, and even veteran pilots may sometimes struggle to keep up with the fast pace of ATC communication. Luckily, there are many simulation options available to help pilots practice proper radio technique and master the ATC communication skills needed for safe flying.

> ### Improve Navigation Skills

Simulation can also help pilots improve and enhance both VFR and IFR navigation skills. If you’re planning a cross-country trip or flying to an unfamiliar airport, you can use a simulator to practice flying the route ahead of time. Simulators can also make it easier to practice entering and executing instrument procedures using onboard navigational devices and equipment.

> ### Mitigate Risk

One of the most significant benefits of using flight simulation is the ability to practice handling in-flight emergencies and risky situations without the threat of any true danger. In a simulated flight, you have the freedom to make mistakes that might be impossible to survive in the “real world.” Using simulation to practice identifying, assessing, and mitigating risk will help you learn how to avoid dangerous situations in the first place. Overall, flight simulation is a valuable way to practice dealing with emergency procedures in a low-stress environment.

Whether it’s used to learn something new, maintain proficiency, or practice emergency procedures, flight simulation is a powerful tool for pilots of all experience levels. Best of all, simulation training can be fun! On days when you can’t get into the air, flight simulation is an effective and affordable way to sharpen your skills, enhance safety, and enjoy flying without ever leaving the ground.

### **Gamification of Flight Simulators**

Despite all the technological improvements currently available in aeronautical training, most accidents still have non-technical skills as contributing factors. In recent years, the International Civil Aviation Organization has been promoting a new training paradigm for crew performance that integrates all kinds of relevant skills, both technical and non-technical. The content of each training session is adapted to the specific improvement needs of each pilot, based on the data obtained in both real operations and simulations, instead of using stereotyped training scripts. This paradigm is called Evidence-Based Training. The assessment of non-technical pilot performance in these changing scenarios is complex, being highly dependent on the experience of the flight instructor. A proof of concept of such an application has been created and tested by aviation personnel directly involved in this type of training. The results show that the use of gamification for flight instructors training in the assessment of pilot’s non-technical competencies is a promising line of work. Furthermore, some recommendations are extracted from this study that can serve as design guidelines for similar projects. 

### **AirSim Flight Simulator**

AirSim (Aerial Informatics and Robotics Simulation) is an open-source, cross platform simulator for drones, ground vehicles such as cars and various other objects, built on Epic Games’ proprietary Unreal Engine 4 as a platform for AI research. It is developed by Microsoft and can be used to experiment with deep learning, computer vision and reinforcement learning algorithms for autonomous vehicles. This allows testing of autonomous solutions without worrying about real-world damage.

AirSim provides some 12 kilometers of roads with 20 city blocks and APIs to retrieve data and control vehicles in a platform independent way. The APIs are accessible via a variety of programming languages, including C++, C#, Python and Java. AirSim supports hardware-in-the-loop with driving wheels and flight controllers such as PX4 for physically and visually realistic simulations. The platform also supports common robotic platforms, such as Robot Operating System (ROS). It is developed as an Unreal plug-in that can be dropped into any Unreal environment. An experimental release for a Unity plug-in is also available.

***

## **Conclusion**


