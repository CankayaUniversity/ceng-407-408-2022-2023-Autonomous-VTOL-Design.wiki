# 1. Introduction
This Software Design Description Report explains what type of system software should be included in our project. This paper contains the system design for the project and a basic overview of the methodologies employed. We will utilize software methodologies to construct the system in this project. Python will be used to aid us with this software section. Our system, in general, consists of a camera system, a detection system, a classification system, a machine learning system, and an image processing system. For the Camera and Detection system, we will rely on the OpenCV and Dlib libraries. Both object detection and object recognition will be handled by OpenCV. The Scikit-Learn and TensorFlow libraries may be used for the system. We will use AirSim application which is a part of Unreal Engine. Airsim includes PX4 for simulating the UAV VTOL flights.
These strategies will be covered in greater detail in subsequent parts.
## 1.1. Aim and Content
This document describes what must be done and how the system may be developed. As a result, the document covers all of the interfaces, diagrams, and interactions that we utilized when developing the project. The goal of our project is to develop a fully autonomous flyable UAV VTOL application that combines image processing and auto route tracker technologies. The use of image processing offers information about the sorts of things. We categorize photos after receiving data from them from processed images. The data collected from photos is used by categorization algorithms, which provide us with new data for detecting new unknown items. Another system of our work area is not only focused on image processing, but also on defining the path on which the UAV will fly. Define flight route is a crucial aspect of autonomous flying. Our system will primarily consist of the following components: • Image processing for describing the type of item • Path defining for flying route • Classification using a Machine Learning Model; and • Vertical takeoff and landing.
## 1.2. Terminology, Definition, and Abbreviations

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
# 2. References
- Autonomous UAV System Development for Payload Dropping Mission. Ghozali S. Hadit, Rivaldy Varianto‡, Bambang Riyanto T.§, Agus Budiyono¤
- Autonomous UAV Path Planning and Estimation. IEEE Robotics & Automation Magazine( Volume: 16, Issue: 2
- An Autonomous UAV System for Video Monitoring of the Quarantine Zones. Dan-Marius DOBREA1, Monica-Claudia DOBREA
- A Survey of Autonomous Control for UAV. 2009 International Conference on Artificial Intelligence and Computational Intelligence
# 3. Summary of Document
In this SDD, we endeavored to offer a complete design description of the Autonomous UAV VTOL. As a consequence, we articulated the design statements of our system. In the first section, we provide a quick introduction of our system and describe its key features. The first section was labeled 1.1: Purpose and Scope. Terminology, Definition, and Abbreviations 1.2. In section 1.1 Purpose of this Document, we stated what this document aims to express as well as the scope of this project. 1.2 defines all special terms used in this study. In addition, in the 2. Reference section, we included sources that we utilized when writing this work. Following that, in the fourth section of the system design, we unveiled our system's complete design architecture. It's broken into three parts: Architectural Design (4.1), User Interface Design (4.2), and Requirement Matrix (4.3). We displayed several drawings of our system and detailed the background of the design idea behind the system in 4.1. Architectural Design. The section 4.2 on User Interface Design describes the overall structure of our system. These designs are depicted as figures with brief explanations. In the 5. Requirement Matrix section, we provided a table structure that displays the relationship between components and requirements in the SRS document. For this goal, we established a relationship between system components and requirements by defining which requirement is met by which component. We confirmed that each need is related to the relevant component. As a result, this study provides a comprehensive description of the UAV VTOL system.
# 4. System Design
This section of system design comprises the system's architectural design, issue description, and which technologies will be employed in our project, as well as User Interface Design and Hardware Design. It also includes diagrams such as Sequence Diagrams, Activity Diagrams, Data Flow Diagrams, and Class Diagrams.
## 4.1. Architectural Design
In this section, we presented the problem, technologies used, and several graphics to provide a greater understanding of our architectural design. As previously indicated, our system will perform three key roles. As a result, we will design an architecture that covers these responsibilities. Figure 1 depicts the fundamental structure of the Autonomous UAV VTOL Simulation.
![WhatsApp Image 2023-01-02 at 04 02 48](https://user-images.githubusercontent.com/62307840/210189137-a3a141a9-8190-4aff-8dc4-8c25fa494c9c.jpeg)
### 4.1.1 Problem Definition 
There are studies on image processing and target detection, which are used in many areas around the world. Simulating drone technology, which is used for purposes such as tracking natural disasters, land controls, separating targeted objects from other objects, is a method used to solve problems that may be encountered. It is necessary to simulate the process in order not to encounter possible disaster scenarios.
### 4.1.2. Technologies Used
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
#### 4.1.2.1. Software Requirements Specification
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
#### 4.1.2.2. Hardware Requirements Specification
> - Computer
### 4.1.3. Data Flow Diagram
> - Context Diagram
![WhatsApp Image 2023-01-02 at 04 42 19](https://user-images.githubusercontent.com/62307840/210190304-c4b54dfa-a488-4ced-918a-38450d441ff2.jpeg)
> - DFD Level 1
![WhatsApp Image 2023-01-02 at 04 59 57](https://user-images.githubusercontent.com/62307840/210190592-b0d06cd4-49a5-49ba-a58d-567a13635039.jpeg)
> - DFD Level 2 for Vertical Takeoff 
>>>![WhatsApp Image 2023-01-02 at 05 00 34](https://user-images.githubusercontent.com/62307840/210190661-748b494a-eef4-4d8b-b619-0bbe3936253a.jpeg)
> - DFD Level 2 for Coodinate Settings
![WhatsApp Image 2023-01-02 at 04 42 26](https://user-images.githubusercontent.com/62307840/210190356-21a57e94-c0e4-42ee-916f-4d15a0d5974f.jpeg)
> - DFD Level 2 for Defining Path
![WhatsApp Image 2023-01-02 at 04 42 30](https://user-images.githubusercontent.com/62307840/210190605-425071c6-a835-47e9-9843-b06db843cdff.jpeg)
> - DFD Level 2 for MoveOnPath
 ![WhatsApp Image 2023-01-02 at 05 04 52](https://user-images.githubusercontent.com/62307840/210190756-d38a483d-a17d-4116-87a8-6325e5eaba87.jpeg)
> - DFD Level 2 for Vertical Landing
 ![WhatsApp Image 2023-01-02 at 04 42 36](https://user-images.githubusercontent.com/62307840/210190842-f1f73e8e-bcd1-4971-92b0-766398b3dd8d.jpeg)

> - DFD for Detection and Tracking Vehicle
> ![WhatsApp Image 2023-01-02 at 04 43 34](https://user-images.githubusercontent.com/62307840/210190882-fc90bd27-3d20-459c-a123-9248b780eece.jpeg)

### 4.1.4. Activity Diagram
>- Activity Diagram for Detection and Tracking Vehicle
![WhatsApp Image 2023-01-02 at 05 12 48](https://user-images.githubusercontent.com/62307840/210190914-1b1759fe-a47b-4839-ba57-7986f3e20ac9.jpeg)
>- Activity Diagram for MoveOnPath
![WhatsApp Image 2023-01-02 at 05 13 17](https://user-images.githubusercontent.com/62307840/210190964-7b2ef669-2d54-4b17-a3dd-a3d381748d24.jpeg)

### 4.1.5. Class Diagram

![WhatsApp Image 2023-01-02 at 05 16 15](https://user-images.githubusercontent.com/62307840/210191027-d238ec38-bf0f-46d9-9892-6800e9070c4f.jpeg)
## 4.1.6. Sequence Diagram
>- Sequence Diagram for Detection and Tracking Vehicle
![WhatsApp Image 2023-01-02 at 05 16 45](https://user-images.githubusercontent.com/62307840/210191067-8af2f3b5-c54e-4cdd-984c-548a0c3628c6.jpeg)
>- Sequence Diagram for MoveOnPath
![WhatsApp Image 2023-01-02 at 05 16 45 (1)](https://user-images.githubusercontent.com/62307840/210191100-4c43ea0f-3434-45ad-ba25-1403d4eff2ed.jpeg)

## 4.2. User Interface Design
### 4.2.1 Target Detection User Interface
![WhatsApp Image 2023-01-02 at 05 19 18](https://user-images.githubusercontent.com/62307840/210191163-fa0bc22e-2dac-4ec1-8f44-a815c7735f96.jpeg)
### 4.2.2 Takeoff Landing User Interface
![WhatsApp Image 2023-01-02 at 05 19 18 (1)](https://user-images.githubusercontent.com/62307840/210191196-d755150a-ef8f-4dba-b4ac-7081e8b7a7f2.jpeg)
### 4.2.3 MoveOnPart User Interface
![WhatsApp Image 2023-01-02 at 05 19 18 (2)](https://user-images.githubusercontent.com/62307840/210191213-6515204a-b022-4e7a-a60f-dfb23c7bb49d.jpeg)



