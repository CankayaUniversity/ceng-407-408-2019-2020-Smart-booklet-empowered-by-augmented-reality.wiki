# Software Requirements Specification

- [1. Introduction](#markdown-header-1-Introduction)
  * [1.1 Purpose of Project](##Purpose-of-Scope)
  * [1.2 Scope of Project](##Scope-of-Project)
  * [1.3 Glossary](#Glossary)
- [2. Overall Description](#heading-1)
  * [2.1 Product Perspective](#sub-heading-1)
  * [2.2 Memory Constaints](#sub-sub-heading-1)
  * [2.3 Operations](#sub-sub-heading-1)
  * [2.4 Adaption Requirements](#sub-sub-heading-1)
  * [2.5 Product Functions](#sub-sub-heading-1)
  * [2.6 Constraints](#sub-sub-heading-1)
  * [2.7 Assumptions and Dependencies](#sub-sub-heading-1)
- [3. Requirement Specification](#heading-2)
  * [3.1 External Interface Requirements](#sub-heading-2)
    + [3.1.1 User Interfaces](#sub-sub-heading-2)
    + [3.1.2 Hardware Interfaces](#sub-sub-heading-2)
    + [3.1.3 Software Interfaces](#sub-sub-heading-2)
    + [3.1.4 Communications Interfaces](#sub-sub-heading-2)
   * [3.2 Funcitonal Requirements](#sub-heading-2)
    + [3.2.1 UML Diagram](#sub-sub-heading-2)
    + [3.2.2 User Use Case Diagram](#sub-sub-heading-2)
    + [3.2.3 Smart Booklet Use Case Diagram](#sub-sub-heading-2)
   * [3.3 Performance Requirements](#sub-heading-2)
   * [3.4 Software System Attributes](#sub-sub-heading-2)
     + [3.4.1 Portability](#sub-sub-heading-2)
     + [3.4.2 Performance](#sub-sub-heading-2)
     + [3.4.3 Adaptability](#sub-sub-heading-2)
     + [3.4.4 Usability](#sub-sub-heading-2)
   * [3.5 Safety Requirements](#sub-sub-heading-2)
- [4. Planning](#heading-2)
   * [4.1 Team Structure](#sub-sub-heading-2)
   * [4.2 Estimation](#sub-sub-heading-2)
- [5. Conclusion](#heading-2)
- [6. References](#heading-2)
# 1.Introduction

## 1.1 Purpose of Project
Our goal is to create a catalog using augmented reality technology. In this catalog, we want to provide a detailed content using QR codes. We have a catalog target where visuality comes to the fore and combines with technology. For the time being, we will design the catalog on behalf of the computer engineering department. We want to create a detailed catalog system by taking into consideration the wishes of our teachers and students. In order to present the computer engineering department in a detailed and realistic way, we aim to provide access to various media data such as photos, videos, links by using QR code.When the user points the camera of the phone as well as the Qr code to the picture in the catalog, the video will be played on the phone. The video will be displayed to the user in the most realistic way.Catalog system for any company school etc. can be designed on behalf of. Our primary goal is to make a more useful and understandable design.
## 1.2 Scope of Project
At the beginning of our project, we aimed to make a catalog system with improved visuality. We know that catalogs are an effective method for people. We strive to make this more effective.
We aim to have sections of the catalog in itself. Each section has its own video, photo, link, 360 degree visuals etc. We aim to separate. Since our project is a computer engineering catalog for the time being, we chose to apply certain surveys to our teachers and students. We will continue to duplicate these options with our advisor. According to their results, the area of each section will be different. Our research shows that this system is not very common in the school catalog system. We wanted to spread it. We will continue to develop the project by combining more ideas and ideas.
## 1.3 Glossary
* **User:** Any person who use the smart booklet.
* **Qr code:** Quick Response code is the trademark for a type of matrix barcode which is a machine-readable optical label that contains information about the item to which it is attached
* **Android:** is a mobile operating system based on a modified version of the Linux kernel and other open source software, designed primarily for touchscreen mobile devices such as smartphones and tablets
* **iOS:** an operating system used for mobile devices manufactured by Apple Inc.
* **AR:** Augmented reality is an interactive experience of a real-world environment where the objects that reside in the real world are enhanced by computer-generated perceptual information, sometimes across multiple sensory modalities, including visual, auditory, haptic, somatosensory and olfactory.
* **360° Vr Videos:** 360-degree videos, are video recordings where a view in every direction is recorded at the same time, shot using an omnidirectional camera or a collection of cameras.
* **Virtual Tour:** A virtual tour is a simulation of an existing location, usually composed of a sequence of videos
* **Qr Scanner:** Qr Scanner display the code and converting it to some useful form
* **SRS:** Software Requirement Specification
# 2. Overall Description
## 2.1 Product Perspective
Smart catalog system is a system that can be used by any company and school. Users can easily access the information they want. He can move around the catalog any way he wants. Using augmented reality, it will reach a much more open catalog visually.We aim to make the catalog available in two ways. Play the video after swipe the QR code and zoom the camera to the picture. The catalog system will be divided into several sections. 360-degree visualization, video and photo maps, etc. to show people the most realistic catalog using QR code. We will offer augmented reality technology.
### 2.1.1 Development Methodology
We aim to use the visualizations at the highest level and integrate them with the user. We will develop a smart catalog on the web by taking advantage of the AR.js library. We will prepare a catalog using videos, links, photos. The libraries we use, which will be a system that can be opened on mobile, provide us this opportunity.
## 2.2 Memory Constraints
## 2.3 Operations
Users will scan the QR codes related to the content of the page with their smart phones. The contents embedded in the code will be displayed on the phone. If the content is a link, s/he can browse the referenced link. If it is a video, s/he can watch, and in the case of 360 videos,  user can give direction as desired. If a map is embedded in the code, s/he can look at the address in detail. With the contents embedded in the code, the user will learn about what is introduced in the catalog thanks to the augmented reality and virtual reality. In the other hand,When you approach the picture from the catalog from your phone and tablet with internet connection, the video in the picture will be played on your device with augmented reality.
## 2.4 Adaption Requirements
Users should have smartphones or tablet with camera working well and access the internet. In Android systems, versions 8 and 9 can automatically scan QR codes without an app. Some older Android versions require an app tos can QR codes. In iOS system, there is no need for any application. The device automatically sees the code without pressing the shutter button. When the camera recognizes the code, a notification appears to open the link in Safari.Users will be able to use the internet with the help of libraries we will use in augmented reality.
## 2.5 Product Functions
In smart booklet, user use two functions : Help,scanning Qr code and images with augmented reality.
Help section: Describes how to use the booklet and for what purpose.
Qr code scanning section:The user scans the Qr code with the smartphone / tablet. Whatever the content introduced on the page, the content that the user will see when the code is scanned will also be relevant. Depending on the content embedded in the code, the user will perform various functions.
Image with augmented reality: The user points the camera of his phone at the picture. Thanks to the interaction of the camera, the picture is played back as a video.Reappears as picture when video is finished

Photo: Photos will be displayed in the phone will consist of a series of photos fluently.
Video: the video on the page can be viewed.
Map: You will have the most detailed information about the address information.
360 videos: A detailed, realistic and easily accessible video about the content introduced with Virtual Reality technology is displayed.
Link: Redirected to website (Mostly used for non-visual or periodically updated topics)
## 2.6 Constraints
There may be constraints because of many things. Because of the user and the other half because of the system. First of all, the code needs to be scanned. And if the code cannot be scanned due to a user-generated problem, it cannot perform smart booklet functions.In the augmented reality, internet may be interrupted, the phone may play video heavily, or problems may arise if the camera is not approached at the right angle to the picture. System-related error, the link placed in the code may be removed / corrupted or inaccessible for any reason.Another may have poor quality of the video or uploaded the wrong video into the picture.
## 2.7 Assumptions and Dependencies
User must have access the internet and smart phone or tablet. And their camera must be in good working order.
# 3. Requirements Specification
## 3.1 External Interface Requirements
### 3.1.1 User Interfaces
The user interface will be worked on iOs and Android sytsems. We use theme for booklet design.  
### 3.1.2 Hardware Interfaces
The application works on Android, IOS mobile devices and tablets. No other hardware is required.
### 3.1.3 Software Interfaces
There are no external software interface requirements. 
### 3.1.4 Communications Interfaces
User must have browser to connect to website. So s/he need to have internet connection
## 3.2 Functional Requirements
### 3.2.1 UMLDiagram
![ilkk](https://user-images.githubusercontent.com/48569716/71411256-a1664380-2659-11ea-8527-ac4816ae9de5.png)

### Initial Step-By-Step Description:
1. Open smart booklet.
2. Scan the QR code to access the content on the number you opened.
3. If you encounter an error, try scanning again.
4. According to the content of the code you read will reach our model.
5. You can read other QR codes if you have any other information you want to reach.
6. Once you have all the information you want, you can turn off the system from your smartphone.

### 3.2.2 User Use Case Diagram
<img width="280" alt="iki" src="https://user-images.githubusercontent.com/48569716/71411332-e25e5800-2659-11ea-97ac-d63ce4c6da69.png">

### Initial Step-By-Step Description:
1. Make sure your smartphone or tablet has internet access without the camera malfunctioning.
2. Point your phone / tablet to the screen to read the code.
3. Set the entire QR code to fit your screen.
4. If you haven't been able to successfully read the code from your phone / tablet, you can try reading another code.
5. Point your phone / tablet to the screen to read the image.
6. Move the camera so that it is parallel to the picture from above and the picture fits on the screen.
7. If you haven't been able to successfully read the video from your phone / tablet, you can try reading another image.
8. Returns to the picture when the video is finished.
9. You can sign out after reaching all the content you want.
### Brief Description:
The main purpose of the smart booklet is to introduce Cankaya University Computer Engineering by reading QR codes or image with augmented reality with media content such as photos, videos, links, maps and 360 videos that we provide with augmented reality.

### 3.2.3 Smart Booklet Use Case Diagram
![sonn](https://user-images.githubusercontent.com/48569716/71411347-f0ac7400-2659-11ea-8533-2e33caa935e7.png)


### Brief Description:
After starting to use the Smart Booklet, the user is given 3 options:
1.Scan QR code or image
2.View help
3.Quit
First, you can review our catalog according to the information you want to reach. You can then scan our desired QR code to access our media with augmented reality inside. These media, photos, videos, links, maps, etc. is presented to you. If an error occurs in the QR code you have read, first make sure that your device is connected to the Internet, that the camera is working well and that you have read the QR code to fit the entire screen. If you are still unable to access content, you can try scanning another QR code. You can reach the information of how you can read QR code in our Help section.AR has been used on pages like cankaya university and computer engineering. the picture directly to the camera of your phone - parallel and 90º angle. The video uploaded to the picture will start playing on your device. When the video ends, you can access the AR content on the other page in the same way. After you reach the information you want, you can log out of the system.

## 3.3 Performance Requirements
## 3.4 Software System Attributes
### 3.4.1 Portability
* All smartphones and tablets using ios and android operating system can use smart booklet.
* Internet connection required.
### 3.4.2 Performance
* Fast internet connection is very important.
* There may be differences in display time depending on the size of the content.
### 3.4.3 Adaptability
* The QR code should be compatible with Android and iOS system as it will open with a browser.
### 3.4.4 Usability
* Each page will contain one or more QR codes or image with AR.
* The user will scan the code and display the page content with augmented reality technology.
## 3.5 Safety Requirements
There will be no security vulnerability as no personal data is received from users.
# 4. Planning
## 4.1 Team Structure
We meet with our advisor Dr. Faris Serdar TAŞEL  every week to meet about the Project. Our members are below:

* Beyza Karagöz
* Deniz Berkay Bıçak 
* Tuğçe Çoban
* Edacan Seyrek

## 4.2 Estimation

![work](https://user-images.githubusercontent.com/48569716/70734146-bc14f000-1d1c-11ea-921e-c7156e401b48.jpg)


# 5. Conclusion
The Software Requirement Specification (SRS) document provides a detailed description of the Smart Booklet project, the interfaces of the system, the functions of the product, the functional requirements and the non-functional requirements. In keeping with this document, the development and implementation of the project will be realized more easily.
# 6. References