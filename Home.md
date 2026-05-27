# Finger Movement Controlled Rhythm Game
Short team name: Ultraviolet-Charon \
Team Members:
- Ethan Dawson (47444908)
- Liam McLean 47400650
- Matthew Moore (48022152)

## Project Overview
This project is a rhythm game controlled by finger movements and distance. The player is recorded using an ESP32-CAM camera, which is used to determine which fingers they are currently holding up using Machine Learning techniques. An HC-SR04 ultrasonic ranger will be used to determine the distance from the controller to the player's hand. This camera feed and the disance between controller and player are used as the inputs for the game.
During the game, a bluetooth speaker will play music. This music depends on the level, with different levels featuring different music tracks. Each music note in a track will be associated with one or more fingers that the player needs to hold up. When the music note is played, the player will need to move their hand, with the correct fingers held up, across a distance threshold measured by the ultrasonic ranger. This is how the player 'plays' a note. Playing the correct notes will increase the player's score and combo multiplier, while playing incorrect or no notes will reset the multiplier. Incoming notes, as well as camera feed, and a display of the ultrasonic values compared to the distance threshold are all displayed using a pygame window. A web dashboard will display high scores for each level so players can compete and compare their scores.

### Key Performance indicators
We will determine the success of the project by the following metrics:
1. Finger detection system can correctly identify the number of fingers held up at least 90% of the time
2. The position detection system can correctly determine distance within +/- 5cm at least 90% of the time
3. The speaker system can properly play music notes in the right order and timing
4. The game display properly displays incoming notes
5. The game display can display the camera feed with limited delay
6. The system properly tracks high scores and displays them on the web dashboard.

After completing the project, we have found that it meets most of the KPIs. The ML techniques used to identify the fingers held up in an image are quite reliable, however it is somewhat limited by the rate the camera can transmit data by, creating some lag. The position detection is surprisingly very accurate and has minimal lag, able to update in near real time. The speaker system can play compressed .wav files, removing the need to manually program songs, though the audio is very crunched. The game display and camera feed properly display, but the camera feed is again limited by the camera's data transfer rate, so there can be significant delay. The system successfully displays high scores for each song on the dashboard

## System Architecture
### Hardware
Block diagram of the system

<img width="701" height="479" alt="BlockDiagramV2" src="https://github.com/user-attachments/assets/0e7380a2-aab3-412d-a40e-e3a601037311" />


### Software
Top-level flow-chart of software implementation
This may be outdated, as we changed many of the network connections

<p>
<img width="603" height="601" alt="image" src="https://github.com/user-attachments/assets/012cb833-18a6-4cea-adfe-620f86792b57" />
</p>

## Algorithms
This project will include data fusion using a Kalman filter to handle inaccuracy or variance in the results from the ultrasonic sensor. Since the ultrasonic sensor will only measure the scalar distance from the player, only a 1-Dimensional Kalman filter will be required. The settings for the Kalman filter (e.g. how much to prioritise the model vs measured results) will depend on the accuracy of readings from the ultrasound sensor. We will experimentally test the device with various Kalman filter settings to find optimal results for the project. Since a rhythm game will require time-sensitive inputs, we will likely prioritise speed of results over precision. The game's design will need to account for this imprecision, for example by using ranges of distances as input rather than precise distances.

To analyze the number of finger the player is holding up a neural network will be used to detect the presence of fingers in an image. This will be done by training a model on images of hands holding up different numbers of finger found online. The training data will be taken from databases of hand images collected for this purpose. When this model is accurate enough it will then be used to determine images that come form the esp32 camera. 

## DIKW Pyramid
<img width="960" height="540" alt="CSSE4011 Project DIKW Diagram" src="https://github.com/user-attachments/assets/c26e4b69-0a60-4c23-bd8a-25e50e01858e" />


The raw data (the camera feed and ultrasonic time between sound wave emitting and receiving) will be used to estimate the player's distance from the ultrasonic ranger and identify the position of the player's fingers. This information will be used to update the Kalman filter model, and determine which of the player's fingers are being held up. These values will then be used as the inputs to control the game.

## Zephyr RTOS Advanced Libraries / Advanced Kernel Features
There is the potential for bluetooth and networking's drivers for the peripherals. The exact libraries are unknown but will involve a more complex connection method between the development board and these peripherals, rather than the simplistic listen and broadcast implementations from previous tasks.

## Project Management
This Gantt chart shows our original project timeline plan, which we mostly followed to complete the project.
<img width="1046" height="887" alt="GanttChartImage" src="https://github.com/user-attachments/assets/4d115451-4742-4877-aad7-757afcac1212" />

## Planned Team Member Roles
This section describes the original plans for the roles of each team member developing the project
### Ethan Dawson
I will be working primarily on data transfer, working between the speaker, serial connections between devices and the web dashboard. This will involve developing a robust multi threaded system on the xiao development board and a reliable method to send and receive between devices. After this is complete, I will be assisting my other team mates with their tasks. 
### Liam McLean
Programmed the ESP-32 Camera to act as a web-server that constantly takes image snapshots. Programmed the PC to make http requests constantly to the ESP-32 Camera server to get the images. Uses a ML library with inbuilt finger detection to detect which finger are up in an image. Added support for the game to get img and finger data as well as ultrasonic data and process them to be used as player inputs and displayed on the game.
### Matthew Moore
I will work on the ultrasonic sensor, Kalman filter, and the actual game. The ultrasonic sensor will involve creating a driver for the HC-SR04 of functions needed for detecting the distance using the formula:\
distance = (recv_time - emit_time) * 0.5 * speed_of_sound \
The functions defined in this sensor driver will be used with the 1-D Kalman filter to track the player's position. After I have created the Kalman filter I will develop the backend for the game using python. This will involve all of the game mechanics, and controls. For controls, I will call from my Kalman filter code and functions created by my teammates to get the player's current inputs, and translate them into game controls to affect the game state. The state of the game will be output for the web view to display.

## Changes to original plans
We made several changes to the original plans as we learnt more about the software:
- Rather than programming individual music notes for each song, we designed a way for the speaker to play wav files, albiet at a low quality. This made it much easier to create levels.
- We changed many of the network connections that we originally planned to connect the systems.
- The function of the web dashboard was greatly changed. Originally is was online, and displayed the game state and camera view. However, we found it was easier to implement the camera view and in-game display using a pygame window. As such, the web dashboard was changed to use localhost, and only store high scores.

## Equipment Required
ESP32-CAM Development Board \
HC-SR04 Ultrasonic Ranger \
M5 stack speaker (I2S) \
XIAO nRF52840 Sense \
Laptop / PC


## Sources and potential sources
- Datasets: There's a bunch of different ones, just find them if we need one
- Medium Article: https://medium.com/@armanlaliwala/building-a-real-time-finger-counting-system-with-opencv-mediapipe-c9f59d4b739d
- Another article I found. This one has a bunch of code: https://medium.com/@iamramzan/finger-counter-using-opencv-and-mediapipe-a142e7faeae4
- Ultrasound is mentioned about slide 30 of the week 5 lecture, though there isn't too much detail. 
- Kalman filter is also mentioned in week 5 lecture