~~Welcome to the 100% autonomous robot creation page!~~
# Welcome to the Metal Moose Vision Wiki Page!
Last year, our lack of a reliable 2-cube autonomous led to our defeat in the finals of the Darwin Division (which definitely has not made T. Larry bitter). This year, we want to make sure that our autonomous is as capable as possible, so we are going to try to incorporate machine learning vision systems that will allow us to accurately find and navigate the field, and accomplish tasks in both autonomous and teleop, assuring that our drive team will have access to the best technology possible to take advantage of their skills and cover for their weaknesses. We are using an external co-processor, the Jetson TX1, and taking advantage of its amazing GPU to process images and then send commands to the main processor, as well as displaying information for the driver. ~~and operator.~~

## OpenCV
OpenCV is the program we are using for computer vision this year. Cascade classifiers are the training models for machine learning, and GRIP is a GUI for creating OpenCV code.
* [OpenCV](https://opencv.org/) - the program used for computer vision
* [OpenCV Java Tutorial](https://opencv-java-tutorials.readthedocs.io/en/latest/index.html) - good guide for installation of OpenCV
* [WPI Vision Resources](https://wpilib.screenstepslive.com/s/currentCS/m/vision) - implementation of OpenCV within WPI Library
* [Cascade Classifiers](https://docs.opencv.org/3.4/dc/d88/tutorial_traincascade.html) - information on the classifiers for object identification... **this has not been figured out yet**
* [Training a CascadeClassifier](https://coding-robin.de/2013/07/22/train-your-own-opencv-haar-classifier.html)
* [GUI for training CascadeClassifier](http://amin-ahmadi.com/cascade-trainer-gui)
* [WPI GRIP pages](https://wpilib.screenstepslive.com/s/currentCS/m/vision/c/194953)

## NetworkTables
NetworkTables allow flexible communication between the RoboRio, Jetson, and Drive Station.
* [NetworkTables](https://wpilib.screenstepslive.com/s/currentCS/m/75361/l/843361-what-is-networktables) - the WPI introduction to NetworkTables
* [NetworkTables Documentation](http://first.wpi.edu/FRC/roborio/beta/docs/java/edu/wpi/first/wpilibj/networktables/NetworkTable.html)
* [More NetworkTables info](http://first.wpi.edu/FRC/roborio/beta/docs/java/edu/wpi/first/networktables/)

## Github Examples or Sources
* [Team 900's Robot Code](https://github.com/FRC900/2018RobotCode) - They used Jetson
* [Deep Vision for Jetson Github](https://github.com/dusty-nv/jetson-inference/blob/master/README.md)

## Jetson Posts
The Jetson TX1 is a coprocessor that will allow us to incorporate GPU-heavy tasks and releive the strain that any vision would put on the RoboRio.
* [WPI Page for Offboard Vision Processing](https://wpilib.screenstepslive.com/s/currentCS/m/vision/l/687863-off-board-vision-processing-in-java)
* [CheifDelphi post on setting up code on boot of Jetson](https://www.chiefdelphi.com/forums/showthread.php?p=1791463#post1791463)
* [Building Vision Libraries on the Jetson](https://wpilib.screenstepslive.com/s/currentCS/m/vision/l/682949-vision-processing-on-an-arm-coprocessor)

## Cameras
Cameras... I think you know this one...
* [WPI on Axis Camera Setup](https://wpilib.screenstepslive.com/s/currentCS/m/vision/l/144985-configuring-an-axis-camera)
* [WPI on Microsoft Lifecam Setup](https://wpilib.screenstepslive.com/s/currentCS/m/vision/l/288981-using-the-microsoft-lifecam-hd-3000)

## Video Streaming Options
* [CameraServer WPILibrary Info](https://wpilib.screenstepslive.com/s/currentCS/m/vision/l/669166-using-the-cameraserver-on-the-roborio)

## General Information
* [Wikipedia Page on Computer Vision](https://en.wikipedia.org/wiki/Computer_vision)
* [WPI General Vision Techniques](https://wpilib.screenstepslive.com/s/currentCS/m/vision/l/682117-strategies-for-vision-programming)
* [WPI PDF on Vision in 2016](https://cpb-us-w2.wpmucdn.com/wp.wpi.edu/dist/1/35/files/2016/05/Vision-in-FIRST.pdf)