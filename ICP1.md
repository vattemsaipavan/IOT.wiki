In the first ICP task, we have developed a project on real time example of traffic signals.

Below are the things followed during the project execution.

**Components/ Hardware Required:**

1. 3 different LED’s (Red, Yellow, Green)
2. Resistors of same value (680 ohms)
3. Connecting wires
4. Breadboard (for circuit connection)
5. Arduino UNO Board
6. Connector (to connect from Arduino board to PC)
7. PC installed with Arduino Software


**Circuit Diagram:**

![](https://github.com/vattemsaipavan/IOT/blob/master/ICP1/Documentation/circuit_diagram.PNG)

**Bread Board Connection:**

![](https://github.com/vattemsaipavan/IOT/blob/master/ICP1/Documentation/bread%20board%20connection.jpeg)


**Circuit Connection Process Steps:**

Below are the steps involved for circuit connection

1. Take the breadboard, 3 different LED’s, 3 resistors.
2. Connect the positive end of the Green LED to one end of the resistor; the other end of the resistor is connected to the 3rd pin of the Arduino Board. The negative end of the LED is grounded to -ve end of breadboard with the help of a connecting wire.
3. Connect the positive end of Red LED to one end of the resistor; the other end of the resistor is connected to the 4th pin of the Arduino Board. The negative end of the LED is grounded to -ve end of breadboard with the help of a connecting wire.
4. Connect the positive end of the Yellow LED to one end of the resistor; the other end of the resistor is connected to the 5th pin of the Arduino Board. The negative end of the LED is grounded to -ve end of breadboard with the help of a connecting wire.
5. Connect the ground pin of the Arduino board to the breadboard ground with the help of a connecting wire.
6. Similarly, connect the VCC or power supply of 5V from the Arduino board to the positive end of the breadboard with the help of a connecting wire.
7. Connect the Arduino board to PC with the help of a USB connector for program compilation and output display.


Program code is written defining the required inputs and outputs in the Arduino software. Run the code to check for errors. Once the compilation is completed, upload the code into the Arduino board to check for output.

**Working/Output:**

Red LED starts blinking first. After few seconds RED LED turns off and yellow LED blinks. Then after the yellow LED turns off and the green LED will start blinking. This process continues.

![](https://github.com/vattemsaipavan/IOT/blob/master/ICP1/Documentation/Output1.jpeg)
![](https://github.com/vattemsaipavan/IOT/blob/master/ICP1/Documentation/Output2.jpeg)
![](https://github.com/vattemsaipavan/IOT/blob/master/ICP1/Documentation/Output3.jpeg)

Video Link: [https://youtu.be/p_iHT5iYSLE](https://youtu.be/p_iHT5iYSLE)