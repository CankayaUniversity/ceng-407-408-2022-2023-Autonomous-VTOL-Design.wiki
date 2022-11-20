
# **Contents**

## **1- Abstract**
Autonomous VTOL Design aims at fully autonomous flight, image processing by acquiring the information necessary for object identification, tracking the identified object at a specified plane and speed, and patrolling on a specified route. It's an interdisciplinary project. The aim is to use the simulator to develop an aircraft so that it can perform certain tasks fully autonomously. Reasons for using his VTOL in this design include points such as adaptation to environmental conditions, difficulty of landing and taking off from the ground, acquisition of high-resolution images and processing of those images, high speed, and ease of use. will be Today, there are many examples of VTOL being widely used in autonomous flight systems, and its scope is growing. VTOL is used to ensure life safety in situations resulting from natural disasters such as wildfires, floods, earthquakes, and landslides. It helps create solutions for disaster-related problems such as real-time information dissemination, photographing the state of the area, and determining the number of people. We can also escort ships for military purposes and provide military-related feedback such as the number of soldiers, types of military weapons and vehicles used, number of civilians and soldiers wounded, etc.

***


## **2- Introduction**
Currently, the spread of self-driving vehicles is progressing rapidly in various fields. The desire to reduce human error in areas such as health, education, and warfare; sustainable operating models; and reaching goals as quickly as possible are just some of the reasons behind the widespread deployment of self-driving vehicles. The use of self-driving cars can be divided into air, land, and sea. VTOL designs are based on the principles of unmanned aerial vehicles and the use of autonomous vehicles in the air. The goal of this project is to develop an unmanned aerial vehicle, build a system to automatically perform vertical take-off and landing mechanisms, enable object detection through image processing capabilities, and track this object with specific speed and distance criteria.

***

## **3- VTOL**
### **3.1- What is VTOL?**
A vertical take-off landing( VTOL) aircraft is a vehicle that can depart, hang, and land vertically. This includes fixed- sect aircraft with the capability to take off and touch down vertically, as well as copters or other aircraft with powered rotors. VTOL aircrafts' capability to take off and land vertically as well as hang, fly sluggishly and land in small spaces distinguishes it from the conventional aircraft.[1]

### **3.2- What are VTOL used for?**
**3.2.1- Health**

> UAV VTOL technology is helping the healthcare industry improve care and security in terms of rapidly delivering vaccines, medicines, and other medical supplies to areas needed to prevent outbreaks of deadly epidemics in a timely manner. Helps transport sick and injured people to medical facilities quickly and safely.[2]

**3.2.2- Education**

> Today, departments providing training in the fields of aviation, machinery, electricity, and software in universities widely use drone and VTOL vehicle technologies to use the data they test in real-time simulations and to test possible new situations. The fact that the vehicles used are exposed to different external factors in real airspace or simulation environments makes the experiences of the students more realistic and reliable.[3][4]

**3.2.3- Delivery**

> In order to meet the rapid growth of the world population and the increasing personal needs, many organizations from the past to the present have preferred different ways to deliver their products to their customers around the world. The use of UAVs, VTOLs, and drones for delivery has often become the preferred choice to ensure fast and reliable delivery and reduce cost.[5]


### **3.3- Included Systems to VTOL**

There are many systems included in UAV VTOL, such as image processing, target detection, object tracking, mapping, autonomous landing and takeoff, patrolling, and autonomous flight.


**3.3.1- Image Processing**

Various techniques have been developed in image processing during the last four to five decades. Most of the
Techniques are developed for enhancing images obtained from unmanned spacecraft, space probes, and military
reconnaissance flights. Because of the easy availability of powerful personnel, image processing systems are becoming increasingly popular.
computers, large-size memory devices, graphics software, etc. Image processing is used in various applications, such as
as[6]:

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

numbers represented by a finite number of bits. The principle advantage of digital image processing methods is their
versatility, repeatability, and the preservation of original data precision. The various image processing techniques are:
* Image preprocessing
* Image enhancement
* Image segmentation
* Feature extraction
* Image classification


> ### History of Image Processing

Digital image processing, or "digital image processing," as it is often called, was developed in the 1960s at Bell Labs, the Jet Propulsion Laboratory, the Massachusetts Institute of Technology, the University of Maryland, and several other research institutes. Application to satellite imagery, conversion from wire photo standards, medical imaging, video telephony, character recognition, and photo enhancement The purpose of early image processing was to improve image quality. It is intended to improve human visual impact. In image processing, the input is a lower-quality image, and the output is an image of improved quality. Common image processing includes image enhancement, decompression, encoding, and compression. The first successful application was at the Jet Propulsion Laboratory (JPL) in the USA. Taking the position of the sun and the lunar environment into account, they applied image processing such as geometric correction, gradient transformation, and noise reduction to thousands of lunar photographs returned by Space Detector Ranger 7 in 1964. used technology. The successful computer mapping of the lunar map was a resounding success. More complex image processing was then performed on the approximately 100,000 photos returned from the spacecraft, resulting in topographic maps, color maps, and panoramic mosaics of the Moon. This yielded excellent results and laid a solid foundation for human landings on the lunar surface. However, the processing costs of the computer equipment of the time were rather high. Things changed in the 1970s when digital imaging became more prevalent and cheaper computers and specialized hardware became available. This allowed the images to be processed in real time for certain issues, such as TV standard conversion. As general-purpose computers have gotten faster, they have assumed the role of dedicated hardware for all but the most specialized and computationally intensive operations. With the availability of fast computers and signal processors in the 2000s, digital image processing became the most popular form of image processing and is widely used because it is not only the most versatile but also the cheapest method[7].

**3.3.2- Target Detection**

Researchers have achieved impressive results in computer vision through the development of deep learning algorithms, hardware requirements, and dataset availability. Object recognition in particular is one of the most important research directions in computer vision, and a number of target recognition techniques have recently been developed. Targets in a scene vary in size, so finding and recognizing targets at different scales is more important. Small object detection and localization errors are challenging and exciting challenges in the task of object identification. It captures the interest of researchers and motivates them to improve the task performance of airborne object detection and tracking to keep pace with increased human effort and minimize efficiency. Deep detection models were developed to address the challenges associated with broad object detection but have contributed to the success of small object detection at a particular level. To improve the detection performance of targets of different sizes, a multi-scale target detection algorithm that uses multi-scale detection training with modified candidate box screening rules is essential. Various target identification techniques include[8]:

* Computer Vision
* Convolutional Neural Network (CNN)
* YOLO (You Only Look Once)
* Radar Methods
* Information Fusion Methods

**3.3.3- Object Tracking**

Object tracking is an application of deep learning where the program takes an initial set of object detections, creates a unique identifier for each initial detection, and tracks the detected objects as they move within frames in the video. In short, object tracking is the task of automatically identifying objects in videos and interpreting them as a series of trajectories with high accuracy. There are often instructions around the object to be tracked. For example, a bounding rectangle that tracks an object and tells the user where the object is on the screen. Various object tracking techniques and algorithms are[9][10]:

* Multiple Object Tracking (MOT)
* General Object Detection
* Single Object Detection
* DeepSORT
* MDNet

**3.3.4- Mapping**


Mapping provides access to a wide variety of information about the region and has been used since the past. First of all
The photographs required for mapping were obtained using terrestrial methods and later, as technology developed, from the air. The air mapping method uses balloons first, then airplanes, and with emergence it began to be used by UAVs.
UAVs are used in today's technology in many fields. One of these areas is topographic mapping and 3D acquisition.
Combine and model aerial photography and UAVs. This saved map provides access to a lot of information about
Specified fields and planned operations can be performed in much less time and at a lower cost. In general, the steps for mapping with UAV are[11]:

* Flight planning,
* Establishment and measurement of ground control points,
* Flight and obtaining aerial photographs,
* Correcting images by uploading them to the software and obtaining other products and maps.


### **3.4- Types of VTOL**

* Tilt Wing Rotor VTOL
* Tiltrotor VTOL
* Tilting ducted fan VTOL
* Tilt jet VTOL
* Aerodyne VTOL
* Thrust vector-controlled VTOL

> **3.4.1- Tilt Wing Rotor VTOL**

Tilt wing rotor aircraft is a type of VTOL as it takes-off and land vertically. It has a horizontal wing for conventional forward flight and it rotates during vertical take-off and landing. These types of aircraft utilize the power of the engine more efficiently in lifting the aircraft but they have less hovering capacity and more susceptible to wind gusts as it has a large area to interact with air during its forward flight[12].


> **3.4.2- Tiltrotor VTOL**

In this type of VTOL, the propeller remains vertical during the take-off and landing like a helicopter but as the speed of aircraft increases the propellers aligns themselves in the forward direction and provide a forward motion thrust. These aircraft are different from tilt-wing aircraft because in this VTOL the only rotor rotates instead of the whole wing[12].

> **3.4.3- Tilting ducted fan VTOL**

In this type of VTOL there are annular-shaped ductswhich accommodate the rotors. These types of VTOL exhibit high cruise speed and high hovering efficiency[12].

> **3.4.4- Tilt jet VTOL**

This type of VTOL configuration is similar to the tilt-rotor as it has jet engines on both corners of the horizontal wing which can move from vertical to
the horizontal position. These types of aircraft can easily perform VTOL action[12].

> **3.4.5- Aerodyne VTOL**

It is the first wingless vertical take-off and landing aircraft. In this configuration, there is a ducted rotor which generates the thrust and lift or both for the flight. In the rear part, it has a conventional tail for forwarding flight[12].

> **3.4.6- Thrust vector-controlled VTOL**

In this VTOL aircraft vectoring is used to develop a vertical take-off and landing thrust. Vectoring is a phenomenon which is utilized to change the direction of thrust. Now, this vectoring is used in fighter jets also[12]. 

***

## **4- Flight Simulators**
### **4.1- What Is Flight Simulator?**

A drone flight simulator is a computer-based software designed to replicate the experience of flying a drone in real life. In a flight simulator, you use a controller connected to the computer in order to control the drone on-screen. In most cases, you run a flight simulator on a Mac or PC, although in some cases you can use a tablet or smartphone for your flight simulation. Most flight simulators will allow you to select the type of drone you are simulating, and choose flight modes based on the skills you want to develop. 

There are two main different types of flight simulator programs out there, intended for different purposes. Any drone flight simulator can help you improve your flying, but different ones target different types of flight skills. 

* The first type aims to help train commercial drone pilots and improve their skills with inspections, photography, videography, etc. 
* The second type, and these are probably the most plentiful, are aimed at providing an introduction to or improving FPV drone racing skills[13].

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

### **4.2- Why Are Flight Simulators Used?**
> 4.2.1- Enhance Training

Modern flight simulators make it possible for pilots to learn both basic and advanced skills. Most student pilots use flight simulation to enhance their flying lessons, but experienced pilots can benefit from simulation training, too. Today’s modern flight simulators now offer customized options to augment training for different types of aircraft and ratings. For example, Redbird Flight Simulations recently developed a new full-motion training device equipped with amphibious Wipaire floats designed to address the unique training requirements for floatplane pilots[14].

> 4.2.2- Maintain Troficiency

Great pilots know the value of proficiency. Maintaining a high level of proficiency will strengthen your skills, reduce safety risks, and ultimately help you become a better pilot. Flight simulators provide a cost-effective way for pilots to practice both routine and rarely-used skills. With simulator training, you can refine your skills in a variety of different flight scenarios that can be tailored to your specific goals[14].

> 4.2.3- Practice ATC Communication

Learning the fundamentals of radio communication can be intimidating for student pilots, and even veteran pilots may sometimes struggle to keep up with the fast pace of ATC communication. Luckily, there are many simulation options available to help pilots practice proper radio technique and master the ATC communication skills needed for safe flying[14].

> 4.2.4- Improve Navigation Skills

Simulation can also help pilots improve and enhance both VFR and IFR navigation skills. If you’re planning a cross-country trip or flying to an unfamiliar airport, you can use a simulator to practice flying the route ahead of time. Simulators can also make it easier to practice entering and executing instrument procedures using onboard navigational devices and equipment[14].

> 4.2.5- Mitigate Risk

One of the most significant benefits of using flight simulation is the ability to practice handling in-flight emergencies and risky situations without the threat of any true danger. In a simulated flight, you have the freedom to make mistakes that might be impossible to survive in the “real world.” Using simulation to practice identifying, assessing, and mitigating risk will help you learn how to avoid dangerous situations in the first place. Overall, flight simulation is a valuable way to practice dealing with emergency procedures in a low-stress environment.

Whether it’s used to learn something new, maintain proficiency, or practice emergency procedures, flight simulation is a powerful tool for pilots of all experience levels. Best of all, simulation training can be fun! On days when you can’t get into the air, flight simulation is an effective and affordable way to sharpen your skills, enhance safety, and enjoy flying without ever leaving the ground[14].

### **4.3- Gamification of Flight Simulators**

Despite all the technological improvements currently available in aeronautical training, most accidents still have non-technical skills as contributing factors. In recent years, the International Civil Aviation Organization has been promoting a new training paradigm for crew performance that integrates all kinds of relevant skills, both technical and non-technical. The content of each training session is adapted to the specific improvement needs of each pilot, based on the data obtained in both real operations and simulations, instead of using stereotyped training scripts. This paradigm is called Evidence-Based Training. The assessment of non-technical pilot performance in these changing scenarios is complex, being highly dependent on the experience of the flight instructor. A proof of concept of such an application has been created and tested by aviation personnel directly involved in this type of training. The results show that the use of gamification( for flight instructors training in the assessment of pilot’s non-technical competencies is a promising line of work. Furthermore, some recommendations are extracted from this study that can serve as design guidelines for similar projects[15].

### **4.4- AirSim Flight Simulators**

AirSim (Aerial Informatics and Robotics Simulation) is an open-source, cross platform simulator for drones, ground vehicles such as cars, and various other objects, built on Epic Games’ proprietary Unreal Engine 4 as a platform for AI research. It is developed by Microsoft and can be used to experiment with deep learning, computer vision, and reinforcement learning algorithms for autonomous vehicles. This allows the testing of autonomous solutions without worrying about real-world damage.

AirSim provides some 12 kilometers of roads with 20 city blocks and APIs to retrieve data and control vehicles in a platform independent way. The APIs are accessible via a variety of programming languages, including C++, C#, Python, and Java. AirSim supports hardware-in-the-loop with driving wheels and flight controllers such as the PX4 for physically and visually realistic simulations. The platform also supports common robotic platforms, such as the Robot Operating System (ROS). It is developed as an Unreal plug-in that can be dropped into any Unreal environment. An experimental release for a Unity plug-in is also available [16].

***

## 5-Conclusion

UAV VTOL technology is used today in many areas such as health, education, transportation, and delivery. Although it has various features such as weight, speed, and working radius, they can be shaped according to the required usage area with features such as image processing, target detection, object tracking, and mapping. The use of drones continues to spread around the world in order to find solutions to daily life problems such as the detection of forest fires, traffic and road conditions, debris caused by earthquakes, and patrolling for security purposes. The point we want to focus on in our project is to create a UAV VTOL that follows the object it identifies, using image processing and target identification features.

***

## 6-References
1.  https://www.techtarget.com/whatis/definition/vertical-takeoff-and-landing-VTOL-aircraft
2.  https://www.updwg.org/wp-content/uploads/2021/04/Importance-of-drones-in-healthcare-delivery-amid-a-pandemic-current-and-generation-next-application.pdf
3.  https://www.scirp.org/journal/paperinformation.aspx?paperid=72321
4.  https://www.easa.europa.eu/en/light/topics/vertical-take-and-landing-vtol
5.  https://guidehouseinsights.com/reports/vtol-and-drone-delivery
6.  https://citeseerx.ist.psu.edu/document?repid=rep1&type=pdf&doi=c3853d6a22f539dfd23ff7a1d97a5241a07eb22d
7.  https://en.wikipedia.org/wiki/Digital_image_processing
8.  https://www.hindawi.com/journals/ddns/2022/3898277/
9.  https://viso.ai/deep-learning/object-tracking/
10.  https://www.techscience.com/csse/v41n3/45536/html
11.  https://viso.ai/deep-learning/object-tracking/
12.  https://iopscience.iop.org/article/10.1088/1757-899X/1116/1/012142/pdf
13.  https://www.droneblog.com/drone-flight-simulator/
14.  https://hartzellprop.com/5-great-reasons-to-use-flight-simulation/#:~:text=Flight%20simulators%20provide%20a%20cost,tailored%20to%20your%20specific%20goals.
15.  https://www.sciencedirect.com/science/article/pii/S1875952122000349#b0125
16.  https://en.wikipedia.org/wiki/AirSim
***
