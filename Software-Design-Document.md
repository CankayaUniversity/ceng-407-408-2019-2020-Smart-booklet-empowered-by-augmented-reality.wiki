# Software Design Document
# 1. Introduction
## 1.1 Purpose
Our goal is to create a catalog using augmented reality technology. Designing a different intelligent catalog system using QR codes in our catalogs. We want to create a new catalog system. We are currently designing this for the computer engineering department only. It will be a catalog rich in content and accessible to the desired information. In order to present the computer engineering department in a detailed and realistic way, we aim to provide access to various media data such as photos, 3D, videos, links using the QR code. The catalog will be presented to the user in the most realistic way. Our primary goal is to make a more useful and understandable design.
## 1.2 Scope
We wanted to use a more powerful visual in our project. Catalogs are one of the most effective methods for people. We want to make it more effective. QR codes in the catalogs with the help of video, 3D, links, etc. We wanted to design a visualized catalog. Nowadays such catalogs are widely used, but we have seen that it is not very common for schools and develop intelligent catalog system on behalf of the school.
## 1.3 Glossary
* **User:** Any person who use the smart booklet.
* **QR Code:** Quick Response code is the trademark for a type of matrix barcode which is a machine-readable optical label that contains information about the item to which it is attached
* **Android**: It is a mobile operating system based on a modified version of the Linux kernel and other open source software, designed primarily for touchscreen mobile devices such as smartphones and tablets.
* **iOS:** An operating system used for mobile devices manufactured by Apple Inc.
* **AR:** Augmented reality is an interactive experience of a real-world environment where the objects that reside in the real world are enhanced by computer-generated perceptual information, sometimes across multiple sensory modalities, including visual, auditory, haptic, somatosensory and olfactory.
* **Activity Diagram:** Activity diagram is defined as a UML diagram that focuses on the execution and flow of the behavior of a system instead of implementation.
* **Sequence Diagram:** A sequence diagram shows object interactions arranged in time sequence.
* **Class Diagram:** A class diagram in the Unified Modeling Language (UML) is a type of static structure diagram that describes the structure of a system by showing the system's classes, their attributes, operations (or methods), and the relationships among objects.
* **Qr Scanner:** Qr Scanner display the code and converting it to some useful form
* **SDD:** Software Design Document
## 1.4 Overview of Document
This documentation contains software design information for the Smart Booklet Empowerted by AR. These details were determined by sequence diagram, activity diagram and class diagram. The design which is designed for the catalog is included in this catalog with all its pages.
## 1.5 Motivation
An exciting team that loves to develop. We think that augmented reality will add a lot to the future. Since we love to design, we wanted to combine our talents in this project. We aimed to improve ourselves with this project.In our project, we aimed to provide users with the most realistic content. With the smart booklet, people will be able to access the content in the catalog in a realistic manner not only by reading and passing a page, but also by means of their phones and software. For the time being, we present the computer engineering department of our school with all aspects (academic staff, laboratories, undergraduate program, etc.). However, we aim to implement this project in other areas in the future. We implement augmented reality and QR code technology in the project. Our project which will be used in smart phones and tablets will be able to work on operating systems such as Android and iOS.

# 2. Design Overview
## 2.1 Description of Problem
Today, most people are searching their catalogs in their free time or something they want, but they may be beyond their guess, because they can't really see it. Because of this problem, they did not use the catalog system very much. According to research on humans, they often use the catalog system to pass the time. We want to break this perception. So we want to get QR codes and photos, 3D images, the presentation we want.
## 2.2 Architecture Design
### 2.2.1 Simulation Design Approach
### 2.2.1.1 Sequence Diagram
![sequence](https://user-images.githubusercontent.com/48842170/72202948-65631900-3476-11ea-8ca4-01eb97697698.png)

First, the user turns on the camera. reads the QR code on the page or the camera according to the instruction on the page. The information given to the code or picture is received and shown to the user. 
### 2.2.1.2 Activity Diagram
![ilkk](https://user-images.githubusercontent.com/48569716/71411256-a1664380-2659-11ea-8527-ac4816ae9de5.png)

The acitivity diagram shows how the application works. After opening the smart booklet, the user scans the QR code or image on the page to the camera of the phone. Retrieves content if successful. If not, it may try to scan another code or image. The application is terminated if it does not want to display any other content.   

### 2.2.1.3 Class Diagram

![class](https://user-images.githubusercontent.com/48842170/72202955-7449cb80-3476-11ea-9c46-cad2a33b993f.png)

The class diagram shows the connection between the components. We can understand what 
is going on in the content, how to get to the activity section as shown in this diagram

### 2.2.1.4 Application Architecture

![app](https://user-images.githubusercontent.com/48842170/72202959-8b88b900-3476-11ea-82e8-61cf2b39c6e0.png)

The architecture of our application is specified in general.

# 3. Use Case Realization
## 3.1 Smart Booklet with AR System
### 3.1.1 UI Design
**Cover page of the smart booklet:** A cover page that the user sees under any circumstances to access the catalog.

**About Cankaya University:** This page provides general information about the school. You can access the video content on this page using the QR code. In order to use the page without error, you must have internet access and smart device.

**Computer Engineering:** A general introduction to computer engineering. The user reads the QR using his smart device. Then you can access the video about the branches of computer engineering. To use the page without error, you must have internet access and smart device.

**Laboratory:** Users can see laboratories at school. In order to use the page without error, you must have internet access and smart device.

**Why Cankaya University Computer Engineering?** : When you read the QR code on the page, there is the answer to the question of choosing Cankaya University Computer Engineering. A short video is being played. Internet access and smart device must be used to use the page without errors

**Undergraduate Program:** This section contains content about undergraduate programs. We can read the QR code from the screen and then access the link. In order to use the page without error, you must have internet access and smart device.

**Academic Stuff:** After reading the QR code, information about academic staff is available. In order to use the page without error, you must have internet access and smart device.

**Contact Information :** Contact information is available for each campus of our school. There are 2 QR codes. You can reach the map, e-mail information with contact information. In order to use the page without error, you must have internet access and smart device.

**Back Cover:** Back cover page of the smart booklet.
### 3.1.2 Database Design
In our project, only the content that will be shown to the user will be kept in our database. These include video, photos, links and map information. There is no need for any user or admin information.
### 3.1.3 User Function Design
The User Function Describes the possible functions of the registered user. There are certain subsystems that allow users to access the content they want to login from the page cover. They can reach certain sub-sections such as getting information about the university and getting information about computer engineering. It is possible to read QR codes and access content such as video. Can be formatted according to requests.
## 3.2 User Interface

**1.Cover page of the Smart Booklet**

<img width="572" alt="kapak" src="https://user-images.githubusercontent.com/48569716/71412782-3ff5a300-2660-11ea-9f17-9a732baaa3c8.png">

**Summary:** Cover page of the smart booklet.  
**Actor:** User  
**Precondition:** None
**Exception:** None  
**Post Conditions:** None     
**Priority:** Low   

**2.About Cankaya University**

<img width="887" alt="hakkında" src="https://user-images.githubusercontent.com/48569716/71412896-b85c6400-2660-11ea-976d-18385fede9e2.png">

**Summary:** The page consist with general information about the school. The user can access the video on this page by reading his/her phone's camera.  
**Actor:** User   
**Precondition:** The smartphones/tablets and internet access.  
**Basic Sequence:**  
1. User must have smartphones/tablets and uninterrupted internet access.
2. User should point the phone in a low and parallel way to the picture.
3. If the application works correctly, the user will be able to view the video properly. 
 
**Exception:** The Internet connection may be lost or the AR may be a problem.  
**Post Conditions:** None  
**Priority:** High  

**3.Computer Engineering**

<img width="881" alt="bil" src="https://user-images.githubusercontent.com/48569716/71412927-f0fc3d80-2660-11ea-9f06-fdb447d24bb5.png">

**Summary:** The page consist with general information about computer engineering. The user can access the video about  branches of computer engineering on this page by reading his/her phone's camera.  
**Actor:** User  
**Precondition:** The smartphones/tablets and internet access.
**Exception:** The Internet connection may be lost or the AR may be a problem.  
**Post Conditions:** None  
**Priority:** High      

**4.Laboratory**

<img width="881" alt="lab" src="https://user-images.githubusercontent.com/48569716/71412989-3c165080-2661-11ea-9ec7-00802b7f0f3c.png">

**Summary:** User can view labs in school in video.  
**Actor:** User  
**Precondition:** The smartphones/tablets and internet access.  
**Exception:** The Internet connection may be lost or the AR may be a problem.  
**Post Conditions:** None  
**Priority:** High  

**5.Why Cankaya University Computer Engineering?**

<img width="886" alt="why" src="https://user-images.githubusercontent.com/48569716/71413029-7122a300-2661-11ea-897e-74307bc07a22.png">

**Summary:** The answer to the question Why choose Çankaya University Computer Engineering is found in the video after reading the picture on the page.  
**Actor:** User  
**Precondition:** The smartphones/tablets and internet access.
**Exception:** The Internet connection may be lost or the AR may be a problem.  
**Post Conditions:** None  
**Priority:** High    

**6.Undergraduate Program**

<img width="878" alt="lisans" src="https://user-images.githubusercontent.com/48569716/71413260-67e60600-2662-11ea-9ae3-128054c4ae04.png">

**Summary:** Page contains information about the undergraduate program. Read the QR code on the page so that it fits perfectly on the screen. Thanks to the code you have read, you can find detailed information on the page from the link embedded in the code.  
**Actor:** User  
**Precondition:** The smartphones/tablets and internet access.  
**Basic Sequence:**
1. User must have smartphones/tablets and uninterrupted internet access.
2. The user should read the QR code on the page to fit the screen exactly on the phone.
3. After reading, the content embedded in the code can access the title of the current page.  
  
**Exception:** The Internet connection may be lost,code may not fit properly into camera or the links may be broken.  
**Post Conditions:** None  
**Priority:** High  

**7. Academic Stuff**

<img width="881" alt="ak" src="https://user-images.githubusercontent.com/48569716/71413299-8cda7900-2662-11ea-8855-d95afadc79eb.png">

**Summary:** After the Qr code is read properly, detailed information about the academic staff will be available.  
**Actor:** User  
**Precondition:** The smartphones/tablets and internet access.
**Exception:** The Internet connection may be lost,code may not fit properly into camera or the links may be broken.  
**Post Conditions:** None  
**Priority:** High  

**8.Contact Information**

![harita](https://user-images.githubusercontent.com/48569716/71418827-aa690c00-267d-11ea-8f09-f03f0a57f857.jpg)


**Summary:** Contact and address information are available on both campuses of the school. There are 2 QR codes on this page. In one of them detailed map information can be accessed and in the other one can be e-mailed directly.  
**Actor:** User  
**Precondition:** The smartphones/tablets and internet access.
**Exception:** The Internet connection may be lost,code may not fit properly into camera or the links may be broken.  
**Post Conditions:** None  
**Priority:** High   

**9.Back Cover**

![arka](https://user-images.githubusercontent.com/48569716/71413446-446f8b00-2663-11ea-8476-9f17c173694b.jpg)

**Summary:** Back cover page of the smart booklet.  
**Actor:** User  
**Precondition:** None. 
**Exception:** None
**Post Conditions:** None  
**Priority:** Low 

# 4. References