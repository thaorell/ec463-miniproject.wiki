# 1. Introduction
Greenhouse gases, much from motor vehicle emissions, have been the major cause of air pollution, causing many public health issues. The project aims to count vehicles in traffic using relatively inexpensive computing resources in an attempt to record and study traffics around Boston University. 

# 2. Method
The material provided was a Raspberry Pi Zero W with a Pi-NoIR camera. We first approached this project by setting up the Pi Zero W. With a 64GB Kingston micro SD card connected to our personal laptops, the operating system Raspbian was downloaded and installed on the card. The card then would serve as storage for the Pi. Configuring the Pi and setting up SSH access was done via USB cable. 

Because live video processing was not a requirement in the project, a video of traffic on the Massachusetts Turnpike, filmed from the Saint Mary Bridge, was used. In terms of software, the team chose to write a Python script and worked with OpenCV, a library for computer vision, for its fast processing and resource efficiency. In addition, it is easier to use with Python comparing to other programming languages. The full version of OpenCV, though a powerful tool, was not needed in this project. We instead install opencv-python, a more compact wrapper of OpenCV, using  ```pip3 install opencv-python```

# 3. Algorithm
There are many car detection and counting algorithms on Github which we learned from (1). The car detection algorithm we decided to use was succinct and functional, but it doesn’t have a counter, so the team has to write an algorithm for vehicle counting based on the available car detection algorithm. 

In the program, OpenCV loads a Haar Cascade classifier using a file, cars.xml, that contains many training data with information and shapes of vehicles. This would train the program to learn about objects that are closely related to a vehicle. After that, it starts looping through each frame of the video and detecting cars using the cascade classifier that was mentioned before. For each vehicle detected, a box will be drawn around the vehicle. In order to count vehicles passing in the video, we drew a line and increment the counter every time the bottom left corner of the vehicle passes the line. And the rate of cars passing by was calculated by dividing the counter by the overall relapsed time (in seconds). Overall, it is a simple but efficient algorithm to count vehicles in motions.

In the program, the team did not write a user defined function, because the code was fairly simple and did not require any reusability. Moving forward, if this mini project is converted to a full-scale traffic monitoring device, it will surely need reusable functions, where one function can call another one and so on. Another reason is debugging, as fixing errors in a large and complex piece of code requires a lot of difficult efforts comparing to in smaller functions. 

# 4. Result
The program is around 85% accurate. Often times, the algorithm is able to accurately calculate the rate of cars passing by the Massachusetts Turnpike. 
![](https://i.imgur.com/m4yWkYN.png)

To see a sample result which processed a video filmed on September 19th, please see video_result.m4v. In different experiments, we measured car rates at different times throughout the day, and found it peaks during rush hours (~9.67 cars per second). During regular hours, it ranges from 0.98 to 2.5 cars per seconds. 

![](https://i.imgur.com/qCbS0Dp.png)
![](https://i.imgur.com/pIETEkm.jpg)

At times, the algorithm could overcount since the shapes of boxes surrounding cars were sometimes inconsistent. To reduce the noise, we could feed the Haar Cascading classifier a larger set of training data including negative data (non-vehicle objects with a label indicating that they are not vehicles), or write an algorithm that would store each car as an object until it fades out from the frame. 

# 5. Challenges
The main challenge in this project is the limited computing resources. The Raspberry Pi Zero W has a memory of 512MB, which restricts many resource-intensive processes especially that of video processing. Therefore, system performance was considered a priority throughout the project. The team tried to choose the most appropriate and simple algorithm for the video processing to fit the Pi’s limited resources and prevent overstressing. However, processing videos on the Pi, with Pi Desktop enabled, was slow because of memory shortage.

We also spent some time to connect the Pi to the Internet. As the Pi had some security weaknesses, the use of encrypted BU wifi was not recommended, so the Pi instead utilized a mobile hotspot to update and install packages. 

# 6. Conclusions
Despite the limited capabilities of the device, the team successfully implemented a system to detect and count vehicles, as well as calculating the rates of traffic around Boston University. 
The work was distributed among both students in the team, with Mohammad handling the hardware setup and Charles programming and configuring the Raspberry Pi. Both members learned valuable lessons about using Raspberry Pi and using the Linux kernel, as well some basic knowledge for machine learning and the Internet of Things. We hope this project can inspire further environmental efforts to curb down greenhouse emissions. 

(1)  https://github.com/andrewssobral/vehicle_detection_haarcascades/

