Welcome to the Home-Assistant-license-plate-recognizer wiki!

This project have objective to recognize license plate and trigger an action as open your home gate.

A big constraint is economic budget:

if you have about 1000€, you can buy a good camera with local software of license plate recognition: it no need to send data on cloud; in this case, you also save many time to spent on this project;
if you very limited economic budget, you can buy cheaper camera with low video resolution and use cloud service as Plate Recognizer to read license plate from single images
if you very limited economic budget, but you don't love to senda data/images on cloud, you can buy cheaper camera with low video resolution buy you have also to buy a TPU to process images locally; but this require more of your time to find the right setup to elaborate images
This project is based on Home Assistant, but you can use any other software to do the same thing!

You can find specific info in each wiki section!


This is a step by step guide to support you to adopt and adapt this integration with your needs/your home/your gate/your economical budget.

In his wiki, I added some alternatives tochange some parts of this project to respect all your requirements/constraints.

In his wiki, I added some tools useful to troubleshoot some typical problem you can encounter in this type of project.

This type of technology goes by several names: 
- License Plate Recognition (LPR), 
- Automatic Number Plate Recognition ([ANPR](https://en.wikipedia.org/wiki/Automatic_number-plate_recognition)), 
- Automated License Plate Readers (ALPR), 
- Number Plate Recognition (NPR).
- Vehicle license plate recognition VLPR
- Car plate recognition CPR
- Car plate reader CPR
- Vehicle recognition identifier VRI

The process of ANPR can be broken down into four main steps:

	1. Reading the image (Locating Potential Plates)
	2. Locating the plate (False Plate Filtering)
	3. Locating and Partitioning the plate characters
	4. Reading the characters

![Image 20230827 123151](https://github.com/user-attachments/assets/223cb2c2-c69f-4e4a-9859-38e4c316ac23)


This is a schema how the system have to work in any way (system-indipendent):

![image](https://github.com/user-attachments/assets/af30444e-62bb-4fd2-9cb6-ff2c916be1a8)

In this project we will have this application flow/automations:
0. car arrive and camera see the motion/license plate
1. Camera motion detection coming from the camera: binary_sensor.camera_gate_motion_datection
2. this trigger HA automation to send image to HA process image_processing
3. HA process image_processing take a webcam snapshot and send it to platerecognizer image_processing.scan for processing to Plate Recognizer Cloud Service
4. if license plate found, event triggered in platerecognizer.vehicle_detected with the related license plate
5. this trigger HA automation to report result in license plate sensor
6. if license plate match license plate sensors sensor.plate_xxx HA automation open gate

