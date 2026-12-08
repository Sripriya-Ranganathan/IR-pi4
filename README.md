# Experiment ___: Object Detection Using IR Sensor and Raspberry Pi 4 with Edge Computing
## Name:
## Reg No:
# Aim
To interface an Infrared (IR) obstacle detection sensor with Raspberry Pi 4, detect the presence of objects, and perform local data processing using edge computing to identify object presence and generate an appropriate response.
# Components Required
1. Raspberry Pi 4 Model B
2. IR obstacle detection sensor
3. LED
4. 220Ω resistor
5. Breadboard
6. Connecting wires
7. Raspberry Pi OS
8. Python programming environment
# Theory
An Infrared (IR) obstacle detection sensor is an electronic device used to detect the presence of objects within a specified range. It works based on the principle of infrared light transmission and reflection.

The IR sensor consists of two main components:
- IR Transmitter: An infrared LED that continuously emits infrared radiation.
- IR Receiver: A photodiode or phototransistor that detects the reflected infrared radiation from nearby objects.
When an object is placed in front of the sensor, the emitted infrared radiation is reflected from the object's surface and detected by the IR receiver. Based on the reflected infrared radiation, the sensor generates a digital output signal.

In this experiment, Raspberry Pi 4 acts as an edge computing device. It receives the digital output from the IR sensor through its GPIO input pin and processes the information locally using a Python program.

The system identifies whether an object is present or absent based on the sensor output.
- Object detected: The IR sensor detects reflected infrared radiation and generates a detection signal. Raspberry Pi identifies the presence of an object and switches ON the LED.
- No object detected: The sensor does not detect sufficient reflected infrared radiation. Raspberry Pi identifies the absence of an object and switches OFF the LED.
The sensor data is processed directly on Raspberry Pi without transmitting the raw data to a cloud server. This reduces communication requirements and enables immediate local responses.
<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/6e67efe3-245b-464a-b432-9f3a19226585" />

This experiment demonstrates IR sensor interfacing, digital input processing, GPIO programming, object detection, and edge computing.

<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/662eca29-d6cb-4968-a661-f19d373c8fa8" />

# Working Principle
The IR obstacle detection sensor works through the following steps:
1. The IR transmitter emits infrared radiation towards the surrounding area.
2. When an object comes within the detection range, the infrared radiation strikes the object's surface.
3. A portion of the infrared radiation is reflected back towards the sensor.
4. The IR receiver detects the reflected radiation.
5. The receiver converts the detected infrared radiation into an electrical signal.
6. The signal conditioning circuit, commonly using an LM393 comparator, compares the receiver signal with a reference threshold.
7. Based on the comparison, the sensor generates a digital output (HIGH or LOW).
# Procedure
Step 1: Configure Raspberry Pi 4
1. Switch ON Raspberry Pi 4.
2. Open the Raspberry Pi operating system.
3. Open the Python programming environment or terminal.
4. Ensure that the GPIO library is installed.
5. Prepare the Raspberry Pi for sensor interfacing.
   
Step 2: Interface the IR sensor
1. Place the IR obstacle detection sensor in the simulation workspace or on the breadboard.
2. Connect the VCC pin of the IR sensor to its specified power supply.
3. Connect the GND pin to Raspberry Pi GND.
4. Connect the OUT pin of the IR sensor to GPIO 17 (Physical Pin 11).
5. Ensure that the sensor output voltage does not exceed the Raspberry Pi GPIO limit of 3.3V.
6. Verify all connections.
   
Step 3: Interface the LED
1. Connect the LED anode to GPIO 27 (Physical Pin 13) through a 220Ω resistor.
2. Connect the LED cathode to GND.
3. The LED acts as an indicator for object detection.
   
Step 4: Develop the Python program
1. Import the RPi.GPIO and time libraries.
2. Configure the GPIO numbering mode using BCM.
3. Configure GPIO 17 as an input pin for the IR sensor.
4. Configure GPIO 27 as an output pin for the LED.
5. Read the digital output from the IR sensor continuously.
6. Use conditional statements to identify the sensor status.
7. If an object is detected, switch ON the LED.
8. If no object is detected, switch OFF the LED.
9. Display the object detection status in the Raspberry Pi terminal.
10. Repeat the process continuously to monitor the presence of objects.
    
Step 5: Execute the program
1. Run the Python program on Raspberry Pi 4.
2. Observe the sensor output when no object is placed in front of the IR sensor.
3. Place an object within the detection range of the sensor.
4. Observe the change in the digital output.
5. Verify that the LED switches ON when the object is detected.
6. Remove the object from the detection area.
7. Verify that the LED switches OFF when the object is no longer detected.
   
Step 6: Perform edge computing
1. Acquire digital sensor data through Raspberry Pi GPIO.
2. Process the sensor input locally.
3. Identify whether an object is present or absent.
4. Generate an immediate response by controlling the LED.
5. Display the processed information locally without requiring cloud communication.

# Output
* Python code
* Circuit Connection
* Code Execution Output
# Result
The object detection system was successfully designed and implemented using an IR obstacle detection sensor and Raspberry Pi 4. The sensor detected the presence of objects based on reflected infrared radiation and generated a digital output signal. Raspberry Pi processed the sensor data locally and controlled the LED according to the object detection status.
