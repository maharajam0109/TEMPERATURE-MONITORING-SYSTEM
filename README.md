# TEMPERATURE-MONITORING-SYSTEM
# Candidate Name: Maharaja M 
# Selected For: Embedded Systems 
# Organization: Codtech IT Solutions Private Limited 
# Duration: 4 Weeks 
# Internship Period: 13 December 2025 - 10 January 2026 
# Intern ID: CTIS088 
# Mentor: Neela Santhosh

TASK DESCRIPTION:
This project presents the design and simulation of a Temperature Monitoring System using an Arduino Uno, developed and tested in the Tinkercad simulation platform. The main objective of this system is to measure the ambient temperature accurately and display the real-time temperature value on a 16×2 LCD display. Such systems are widely used in industrial automation, environmental monitoring, smart homes, and electronic equipment protection.

At the heart of the system is the Arduino Uno microcontroller, which acts as the central processing unit. It continuously reads temperature data from a temperature sensor (such as TMP36 or LM35), processes the analog signal, and converts it into a readable temperature value in degrees Celsius. The temperature sensor produces an output voltage proportional to the surrounding temperature, allowing precise and continuous monitoring.

The sensor is interfaced with the analog input pin of the Arduino. The analog-to-digital converter (ADC) inside the Arduino converts the sensor’s analog voltage into a digital value. This value is then mathematically converted into temperature using predefined calibration formulas within the Arduino program. The processed temperature data is updated in real time, ensuring accurate monitoring of environmental changes.

A 16×2 LCD module is used as the output display device. It provides a clear visual representation of the temperature data, displaying both the label and the numerical temperature value. The LCD is interfaced with the Arduino using multiple digital pins, operating in either 4-bit or 8-bit communication mode. This reduces wiring complexity while ensuring reliable data transmission between the microcontroller and the display.

A potentiometer is connected to the LCD to control its contrast level, allowing the displayed characters to be clearly visible under different lighting conditions. A current-limiting resistor is also used to protect the LCD backlight from excessive current, ensuring safe and stable operation of the display.

All components are mounted on a breadboard, which allows easy connections and modifications without permanent soldering. The system is powered using the Arduino’s regulated 5V supply, and proper grounding is maintained to ensure accurate sensor readings and noise-free operation.

The entire system is simulated in Tinkercad, which provides a virtual environment to design circuits, upload Arduino code, and observe real-time outputs without requiring physical hardware. This approach helps in understanding sensor behavior, debugging code, and verifying circuit connections before actual implementation. The simulation also allows users to vary temperature values and instantly observe changes on the LCD display.

In conclusion, this temperature monitoring system effectively demonstrates the integration of sensors, microcontrollers, and display devices to build a practical embedded system application. It serves as an excellent beginner-to-intermediate level project for learning Arduino programming, sensor interfacing, and real-time data display. The project can be further expanded by adding features such as data logging, wireless transmission, alarm systems, or IoT-based cloud monitoring, making it highly scalable for real-world applications.

OUTPUT LINK:
https://www.tinkercad.com/things/7NudvGVTDgA-temperature-monitoring-system/editel?returnTo=https%3A%2F%2Fwww.tinkercad.com%2Fdashboard

OUTPUT IMAGE:
<img width="1486" height="713" alt="image" src="https://github.com/user-attachments/assets/ce2da163-1ab2-4eb3-a28c-a574cf38b4cc" />
