# TEKNOFEST Rocket Avionics

**Avionics software tests and block diagrams for a mid-altitude rocket, TEKNOFEST Rocket Competition**

R Rocket Team (R Roket Takımı), Sakarya University · January 2024 – June 2024

The team reached the **Critical Design Report (CDR)** stage. This repository covers my part of the project: the avionics software tests and the block diagrams. The rest of the rocket was the work of the team.

## My role

I worked on the avionics system that makes the rocket release its payload as it starts to descend:

- Tests of the **pressure sensor**, the **accelerometer/gyroscope** and the **GPS module**
- Block diagrams of the avionics system

## Avionics system

The design uses three separate computers with no electrical or wireless link between them:

| Computer | Hardware | Task |
| --- | --- | --- |
| Custom flight computer | STM32F407, 10-DOF IMU, GPS, LoRa, SD card | Triggers separation, logs flight data and sends it to the ground station |
| Commercial flight computer | RRC3 Sport Altimeter | Triggers separation from its own pressure sensor |
| Communication board | Arduino Nano, GPS, LoRa | Reports the position, because the RRC3 has no GPS or radio |

### Custom flight computer

![Block diagram of the custom flight computer](docs/diagrams/flight-computer-block-diagram.png)

| Part | Use |
| --- | --- |
| STM32F407G-DISC1 | Evaluates the sensor data and sends the separation signal |
| 10-DOF IMU (BMP180 and MPU9255) | Pressure and temperature for altitude, acceleration and angle to the ground |
| NEO-6M GPS | Position |
| LoRa E220-900T30D | Data link to the ground station |
| SD card module | Flight data logging |
| Optocoupler and BJT | Switch the separation output and prevent uncontrolled triggering |

### Commercial flight computer

<img src="docs/diagrams/commercial-computer-diagram.png" alt="Diagram of the commercial flight computer" width="420">

## Separation algorithm

![Flowchart of the separation algorithm](docs/diagrams/separation-algorithm.png)

Sensor data passes through a Kalman filter before any decision is made.

1. **First separation, payload release:** altitude has reached 2200 m and the angle to the ground is below 60°.
2. **Second separation:** the first one has happened, the acceleration direction is negative and the altitude is between 400 and 600 m.

## Tests

The tests were done on 13 May 2024 on a breadboard with an Arduino Uno. An LED stood in for the separation signal.

| Test | Hardware | Pass criterion | Result |
| --- | --- | --- | --- |
| Angle to the ground | MPU6050 | LED turns on above 30° | Passed |
| Pressure change | BMP280 | LED turns on when pressure falls below the set value | Passed |
| GPS over LoRa, short range | NEO-6M, 2 × LoRa E220-900T30D | Coordinates arrive in readable form | Passed |
| GPS over LoRa, 60 m | NEO-6M, 2 × LoRa E220-900T30D | Coordinates arrive and match the real position | Passed |

The bench tests used the MPU6050 and BMP280, while the flight computer design uses a 10-DOF IMU. The thresholds were test values, not flight values.

### Angle to the ground

The sensor was calibrated while still, then tilted by hand. The LED turned on once the angle passed 30°.

| Setup | Serial output |
| --- | --- |
| <img src="docs/tests/mpu6050-tilt-test.jpg" alt="MPU6050 tilt test with the LED on" width="400"> | <img src="docs/tests/mpu6050-tilt-console.jpg" alt="Serial output with an angle of about 31 degrees" width="330"> |

### Pressure change

The whole circuit was sealed in a vacuum bag, and a vacuum cleaner lowered the pressure. The reading fell from about 101.6 kPa to about 91.0 kPa, and the LED turned on below the set value.

| Setup | Serial output |
| --- | --- |
| <img src="docs/tests/bmp280-vacuum-test.jpg" alt="BMP280 test inside a vacuum bag with the LED on" width="370"> | <img src="docs/tests/bmp280-pressure-console.jpg" alt="Serial output with a pressure of about 91 kPa" width="370"> |

Video: [Algorithm test](https://youtube.com/shorts/0tS3xiwtJTg)

### GPS and LoRa link

One Arduino read the GPS module and sent the latitude and longitude through a LoRa transmitter. A second Arduino received the data and printed it to the serial monitor. The link worked at short range and at 60 m.

| Transmitter with GPS | Receiver |
| --- | --- |
| <img src="docs/tests/lora-gps-transmitter.jpg" alt="LoRa transmitter circuit with GPS" width="370"> | <img src="docs/tests/lora-receiver.jpg" alt="LoRa receiver circuit" width="370"> |

<img src="docs/tests/gps-serial-monitor.jpg" alt="GPS coordinates on the serial monitor" width="500">

Video: [Communication test](https://www.youtube.com/watch?v=KAloz4Bjfm8)
