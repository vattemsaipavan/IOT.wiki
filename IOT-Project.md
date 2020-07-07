### Use case:
 Adafruit Visualization of the IOT sensors for professional Looks.
The Lab assignment is based on Smart IOT system that will have the capability of designing the Weather station. In order complete this project you will be required to use pulse sensor, Temperature sensor, Light sensor, UV Sensor, Barometer sensor and the dust sensor and MQ135 sensor. Finally, all the sensors data should be visualized in the adafruit dashboard as an alternative visualization for ThingSpeak server.

### Components Required:

1. Bread Board
2. Arduino
3. connecting wires
4. LCD
5. Bluetooth Module
6. Temperature sensor
7. Humidity Sensor
8. Dust sensor
9. Barometer sensor
10. Wi-Fi module
11. LEDs
12. Thingspeak Account
13. Adafruit IO account

### Implementation:

1. Write the sketch for every sensor operation and set threshold values.
2. These threshold values is to notify when the sensor shows reading above it by using LED blinking operation.
3. Connect the sensor connections as shown in the below images.
4. Connect Arduino and upload the code to it.
5. Now we can see each sensor giving the reading corresponding to it.
6. The green LED will be lighting when the sensor readings are below threshold values.
7. As soon as the readings cross threshold limit, green LED will be off, and the buzzer will start producing the sound along with the red LED lightning up.
8. Now as we are getting the readings from sensors, its time to send this data and visualize in thingspeak server.
9. We have created a channel in thingspeak and got the required API keys.
10. We have included the thingspeak code in the same code file and sending the sensors data received to thingspeak api.
11. Now we can see the sensor readings being visualized in thingspeak as shown in the below image.
12. From thingspeak, the data will be sending to adafruit using HTTP call.
13. We have created user account in adafruit.
14. We wrote a python script to send the data from thingspeak to adafruit.
15. In adafruit, there are several ways to visualize the data by selecting one and set the different features.
16. All the sensors data has been visualized and shown in adafruit (refer the below images).
17. We have also used MIT to develop an android application which controls all the sensors and notify the sensor data to the user in the application.

### Work Distribution:
### Akhil Kanugolu & Vattem Sai Pavan
1. Worked on the integration of the Temperature, barometer meter, MQ135 sensors and plotted graphs and displayed in the adafruit
2. Worked on the wifi module to transfer data to thingspeak
3. Implemented Temperature, barometer meter, MQ135 sensors data in MIT Inventor application
4. Integrated the buzzer for all the sensors
5. Added Bluetooth sensor for implementation of the MIT App Inventor 
### Jagadeesh Maroju & Pavan Yannamaneni        
1. Implemented the Light Sensor and integrated the Dust sensor module and plotted graphs in the thingspeak data.
2. Displayed all the Sensor results on LCD Screen
3. Implemented Light Sensor and Dust sensor in MIT Inventor application
4. Indicating the LED lights toggling for all the sensors
5. Documentation of all the modules

### Outputs:
![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.25.14%20PM%20(1).jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.25.14%20PM.jpeg)


![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.25.15%20PM.jpeg)



![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.25.16%20PM.jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.25.17%20PM%20(1).jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.25.18%20PM.jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.25.18%20PM.jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.26.36%20PM.jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.28.05%20PM.jpeg)