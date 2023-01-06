
# **Contents**

## **1- Abstract**
The goal of Autonomous VTOL Design is to achieve completely autonomous flying, image processing by gathering the information required for object recognition, monitoring the detected item at a set plane and speed, and patrolling along a predefined path. It's a multidisciplinary endeavor. The goal is to utilize the simulator to create an airplane that can execute specific functions completely autonomously. Reasons for adopting his VTOL in this design include environmental adaption, difficulty of landing and taking off from the ground, capture of high-resolution photos and image processing, high speed, and ease of usage. There are several examples of VTOL being widely employed in autonomous flying systems today, and its application is expanding. VTOL is utilized to protect life safety in natural catastrophe circumstances such as wildfires, floods, earthquakes, and landslides. It contributes to the development of solutions for disaster-related issues such as real-time information transmission, photographing the condition of the region, and identifying the number of individuals. We may also escort ships for military purposes and offer military-related information such as the number of personnel, types of military weaponry and vehicles deployed, civilian and soldier casualties, and so on.

***


## **2- Introduction**
Currently, the proliferation of self-driving vehicles is accelerating in a variety of industries. The need to decrease human error in sectors such as health, education, and combat; long-term operating models; and achieving goals as rapidly as feasible are only a few of the factors pushing the broad deployment of self-driving cars. The usage of self-driving automobiles may be split into three categories: air, land, and sea. VTOL designs are based on unmanned aerial vehicle concepts and the utilization of autonomous vehicles in the air. The purpose of this project is to create an unmanned aerial vehicle, create a system that can autonomously conduct vertical take-off and landing mechanisms, identify objects using image processing capabilities, and track this item using particular speed and distance parameters.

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

numbers encoded in a limited amount of bits The adaptability, reproducibility, and retention of original data accuracy are the primary benefits of digital image processing systems. Image processing techniques include:

* Image preprocessing
* Image enhancement
* Image segmentation
* Feature extraction
* Image classification


> ### History of Image Processing

Digital image processing, sometimes known as "digital image processing," was invented in the 1960s at Bell Labs, the Jet Propulsion Laboratory, the Massachusetts Institute of Technology, the University of Maryland, and numerous other research institutions. Satellite imagery, conversion from wire photo standards, medical imaging, video communication, character recognition, and photo enhancement are all possible applications. The first goal of image processing was to increase image quality. Its purpose is to improve human visual impact. In image processing, the input is a lower-quality image, and the output is a higher-quality image. Image enhancement, decompression, encoding, and compression are all examples of common image processing. The Jet Propulsion Laboratory (JPL) in the United States was the first to successfully apply the technology. They employed image processing techniques such as geometry correction, gradient modification, and noise reduction to hundreds of lunar photos taken by Space Detector Ranger 7 in 1964, taking into consideration the position of the sun and the lunar environment. The computer mapping of the lunar map was a smashing success. The over 100,000 photographs returned from the spacecraft were subsequently subjected to more advanced image processing, resulting in topographic maps, color maps, and panoramic mosaics of the Moon. This produced good findings and set the groundwork for human landings on the lunar surface. However, the processing expenses of the time's computer technology were rather expensive. Things began to change in the 1970s, when digital imagery became more common and less expensive computers and specialized hardware became accessible. This enabled photos to be handled in real time for difficulties like TV standard conversion. As general-purpose computers became faster, they replaced specific hardware for all but the most specialized and computationally costly activities. With the emergence of powerful computers and signal processors in the 2000s, digital image processing became the most popular and commonly utilized kind of image processing since it is not only the most versatile but also the most cost-effective way[7].

**3.3.2- Target Detection**

Researchers in computer vision have achieved significant results by developing deep learning algorithms, technology requirements, and dataset availability. One of the most significant research topics in computer vision is object recognition, and a variety of target identification approaches have recently been created. Because the size of the objects in a scene varies, detecting and recognizing targets at different scales is increasingly crucial. In the process of object identification, small item detection and localization mistakes are tough and fascinating problems. It captures the interest of researchers and motivates them to improve the task performance of airborne object detection and tracking to keep pace with increased human effort and minimize efficiency. Deep detection models were developed to address the challenges associated with broad object detection but have contributed to the success of small object detection at a particular level. To improve the detection performance of targets of different sizes, a multi-scale target detection algorithm that uses multi-scale detection training with modified candidate box screening rules is essential. Various target identification techniques include[8]:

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

Tilt wing rotor aircraft are VTOLs because they take off and land vertically. For typical forward flight, it features a horizontal wing that rotates during vertical take-off and landing. These aircraft use the engine's power more effectively in lifting the aircraft, but they have less hovering capability and are more sensitive to wind gusts since they have a broad surface to interface with air during forward flight[12].


> **3.4.2- Tiltrotor VTOL**

The propeller of this form of VTOL remains vertical during take-off and landing, similar to a helicopter, but as the aircraft's speed increases, the propellers align themselves in the forward direction and produce forward motion power. These aircraft vary from tilt-wing aircraft in that just the rotor turns rather than the entire wing[12].

> **3.4.3- Tilting ducted fan VTOL**

The rotors are housed in annular-shaped ducts in this form of VTOL. These VTOLs have a fast cruising speed and a good hovering efficiency[12].

> **3.4.4- Tilt Jet VTOL**

This VTOL structure is comparable to the tilt-rotor in that it features jet engines on both corners of the horizontal wing that can shift from vertical to horizontal. These aircraft can readily do VTOL maneuvers[12].

> **3.4.5- Aerodyne VTOL**

It is the world's first vertical take-off and landing aircraft with no wings. A ducted rotor creates propulsion and lift, or both, for the flight in this arrangement. It features a typical tail for forward flying in the back[12].

> **3.4.6- Thrust vector-controlled VTOL**

Vectoring is employed in this VTOL aircraft to provide vertical take-off and landing thrust. Vectoring is a phenomena that is used to shift the thrust direction. Vectoring is being employed in fighter planes as well[12]. 

***

## **4- Flight Simulators**
### **4.1- What Is Flight Simulator?**

A drone flight simulator is a piece of computer software that simulates the experience of flying a drone in real life. To operate the drone on-screen in a flight simulator, you utilize a controller linked to the computer. In most circumstances, a flight simulator is operated on a Mac or PC, however in other cases, a tablet or smartphone can be used for flight simulation. Most flight simulators will let you choose the type of drone you want to simulate as well as the flying modes you want to practice.

There are two sorts of flight simulator programs available, each designed for a specific purpose. Any drone flight simulator may help you improve your flying abilities, but various ones focus on different aspects of flight.

* The first type aims to assist commercial drone pilots in training and improving their skills in inspections, photography, videography, and other areas.
* The second type, and perhaps the most common, is focused at offering an introduction to or improvement of FPV drone racing abilities.[13].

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

### **4.2- Why Are Flight Simulators Used?**
> 4.2.1- Enhance Training

Pilots may acquire both fundamental and advanced abilities using modern flight simulators. Most student pilots utilize flight simulation to supplement their flying education, but experienced pilots can benefit as well. Modern flight simulators can provide tailored choices to supplement training for various types of aircraft and ratings. Redbird Flight Simulations, for example, has just built a new full-motion training device outfitted with amphibious Wipaire floats to satisfy the special training needs of floatplane pilots[14].

> 4.2.2- Ensure Proficiency

Great pilots understand the importance of proficiency. Maintaining a high level of proficiency will improve your abilities, eliminate safety concerns, and help you become a better pilot in the long run. Flight simulators allow pilots to train both routine and infrequently utilized abilities at a low cost. Simulator training allows you to hone your abilities in a range of flying scenarios that may be personalized to your unique goals[14].

> 4.2.3- Exercise ATC Communication

Learning the foundations of radio communication can be overwhelming for student pilots, and even experienced pilots may struggle to keep up with the quick speed of ATC communication at times. Fortunately, there are several simulation alternatives available to assist pilots in practicing good radio technique and mastering the ATC communication skills required for safe flight[14].

> 4.2.4- Improve Navigation Skills

Pilots can also use simulation to learn and strengthen their VFR and IFR navigation abilities. If you're traveling across the nation or to an unknown airport, you may utilize a flight simulator to practice flying the route ahead of time. Simulators can also help you practice inputting and performing instrument procedures with onboard navigation devices and equipment[14].

> 4.2.5- Risk Reduction

One of the most major advantages of utilizing flight simulation is the opportunity to practice dealing with in-flight crises and perilous scenarios without the risk of actual harm. In a virtual flight, you have the opportunity to commit mistakes that might be fatal in the "real world." Practicing recognizing, analyzing, and reducing risk via simulation will teach you how to avoid harmful situations in the first place. Overall, flight simulation is a useful tool for practicing emergency procedures in a low-stress situation.

Flight simulation is a valuable tool for pilots of all experience levels, whether it's used to learn something new, maintain skill, or rehearse emergency procedures. Most importantly, simulation training may be enjoyable! Flight simulation is an excellent and economical approach to develop your abilities, improve safety, and enjoy flying without ever leaving the ground on days when you can't go in the air[14].

### **4.3- Gamification of Flight Simulators**

Despite all of the technological advances in aviation training accessible today, non-technical abilities continue to play a role in the majority of accidents. In recent years, the International Civil Aviation Organization (ICAO) has advocated for a new training paradigm for crew performance that incorporates all important abilities, both technical and non-technical. Instead of employing standardized training scripts, the content of each training session is tailored to the individual development requirements of each pilot, based on data gathered in both real operations and simulations. Evidence-Based Training is the name given to this methodology. The assessment of non-technical pilot performance in these shifting settings is complicated and heavily dependent on the flight instructor's experience. Aviation employees directly involved in this form of training developed and tested a proof of concept for such an application. The findings indicate that the application of gamification (for flight instructor training in the assessment of pilots' non-technical abilities) is a potential avenue of research. Furthermore, certain ideas from this study might be used as design guides for comparable initiatives[15].

### **4.4- AirSim Flight Simulators**

AirSim (Aerial Informatics and Robotics Simulation) is a cross-platform open-source simulator for drones, ground vehicles such as automobiles, and several other items, based on Epic Games' proprietary Unreal Engine 4 as a platform for AI research. It was created by Microsoft and can be used to test deep learning, computer vision, and reinforcement learning algorithms for self-driving cars. This enables the testing of autonomous solutions without concern for real-world consequences.

AirSim includes 12 kilometers of roadways, 20 city blocks, and APIs for retrieving data and controlling cars that are platform agnostic. C++, C#, Python, and Java are among the programming languages that may use the APIs. For physically and aesthetically accurate simulations, AirSim supports hardware-in-the-loop with driving wheels and flight controllers such as the PX4. The platform also supports popular robotic platforms like the Robot Operating System (ROS). It is created as an Unreal plug-in that can be used in any Unreal environment. There is also an experimental release of a Unity plug-in available[16].

***

## 5-Conclusion

UAV VTOL technology is being employed in numerous fields, including medicine, education, transportation, and delivery. Although it has many properties such as weight, speed, and operating radius, they may be formed based on the desired usage area by including functions like as image processing, target detection, object tracking, and mapping. Drones are increasingly being utilized to solve problems in everyday life, such as detecting forest fires, traffic and road conditions, earthquake debris, and security patrols. The goal of our research is to develop a UAV VTOL that follows the item it detects utilizing image processing and target recognition characteristics.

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
