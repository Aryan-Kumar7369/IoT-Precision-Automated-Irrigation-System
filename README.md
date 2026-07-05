
# IoT-Based Autonomous Precision Irrigation System
![Hacksagon 2026 Top Performers - Hardware & Software Domain](https://img.shields.io/badge/Hacksagon%202026-Top%20Performers%20%F0%9F%8F%86-gold?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0xMiAyTDE1LjA5IDguMjZMMjIgOS4yN0wxNyAxNC4xNEwxOC4xOCAyMS4wMkwxMiAxNy43N0w1LjgyIDIxLjAyTDcgMTQuMTRMMiA5LjI3TDguOTEgOC4yNkwxMiAyWiIvPjwvc3ZnPg==)
![IoT](https://img.shields.io/badge/IoT-ESP32-00979D?style=for-the-badge&logo=espressif&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Realtime-DD2C00?style=for-the-badge&logo=firebase&logoColor=yellow)
![ML Powered](https://img.shields.io/badge/ML-Powered-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white)
## 🎯 Problem Statement
Agricultural water management faces two critical challenges: **over-irrigation** leading to water waste and root diseases, and **under-irrigation** causing crop stress and reduced yield. Traditional irrigation methods lack the precision to address the micro-variability of soil conditions across different zones of a farm.

## 💡 Our Solution
A fully autonomous IoT-based smart irrigation system that divides farmland into micro-zones and deploys a custom-built four-wheeled robotic rover to collect precise soil health data *in-situ*. The system automatically triggers zone-specific sprinkler irrigation only when and where it is needed, optimizing water usage to the exact requirements of the specific crop being grown.

The project integrates three core subsystems working in harmony:

1.  **🤖 Autonomous Soil Sampling Rover**: A custom 4WD robot with a rack-and-pinion sensor deployment mechanism.
2.  **🖥️ Intelligent Web Dashboard**: A real-time monitoring interface with ML-driven irrigation logic.
3.  **🚿 Automatic Valve Actuation System**: A network of solenoid valves controlled wirelessly for granular irrigation.

####
![Project Images](https://res.cloudinary.com/dfll8qs0d/image/upload/v1783240902/project_images_gl9zah.png)

## 🏆 Hackathon Achievement
### Hacksagon 2026
**Top Performers Certificate** 

*Agriculture Track | Hardware & Software Domain*

Our team's innovative integration of robotics, embedded systems, and machine learning for tangible agricultural impact was recognized among the top projects in the hackathon.

## 🔧 System Architecture & Workflow

The platform operates as a closed-loop automated system divided into three primary components:

### 1. Autonomous Bot
* **Mobility:** Built on a robust 4-wheeled chassis capable of navigating uneven farm terrain.
* **Mechanism:** Equipped with a custom-engineered **rack and pinion mechanical actuator** driven by a high-torque motor to mechanically insert and extract a heavy-duty probe into the ground safely.
* **Sensing:** Integrates an industrial-grade **7-in-1 Soil NPK Sensor** that gathers:
  * Nitrogen (N), Phosphorus (P), Potassium (K) levels
  * Soil Moisture content
  * Temperature
  * Electrical Conductivity (EC)
  * pH levels
* **Core Processing:** Powered by an **ESP32 Microcontroller** which samples the sensor values via RS485/Modbus protocol and transmits the geo-tagged zone metrics directly to the cloud.

### 2. Live Analytics Dashboard
* **Backend Pipeline:** Written in Python/Node, hosting a specialized **Machine Learning Model**. The model intakes the specific crop type cultivated in a zone alongside historic environmental variables to output dynamic, highly optimized **soil moisture thresholds**.
* **Frontend UI:** A responsive, real-time web interface mapping data node-by-node. Farmers can remotely monitor live chemical/moisture levels per zone without manual field testing.
* **Decision Core:** The backend constantly cross-references the live sensor data stored in Firebase against the dynamic ML threshold markers.

### 3. Smart Valve Network
* **Actuation:** Distributed physical automated valves coupled with localized sprinkler arrays.
* **Control Unit:** Individual **ESP32 units** act as node-controllers listening natively to specific Firebase paths.
* **Workflow Loop:** If a zone's moisture drops below the ML-defined optimal threshold, the backend flags that zone in Firebase. The respective node ESP32 instantly intercepts this flag, triggers a relay to open the physical water valve, and closes it autonomously once the moisture level reaches its optimal upper limit.

## 🛠️ Tech Stack & Hardware Components

### Software Ecosystem
* **Frontend:** HTML5, CSS3, JavaScript (Dashboard Layout)
* **Backend:** Python (Flask/FastAPI) / Node.js
* **Machine Learning:** Scikit-Learn / Pandas (Dynamic Crop Thresholding)
* **Cloud Database:** Firebase Realtime Database (RTDB)
* **Firmware Environment:** Arduino IDE (C++)

### Hardware Components
* **Microcontrollers:** ESP32 Development Boards (NodeMCU compatible)
* **Sensors:** Industrial 7-in-1 Soil NPK Meter (RS485 Modbus)
* **Actuators:** High-torque DC motors / Steppers (for Rack & Pinion), Solenoid Water Valves (12V/24V)
* **Relays:** Optocoupler Isolated 5V/12V Relay Modules
* **Communication Interface:** MAX485 TTL to RS485 converter (for reading the NPK sensor)
* **Chassis:** 4WD Robotic Platform with high-ground-clearance off-road wheels

## 👥 Contributors & Acknowledgements
* **Aditya Pratap Singh**
* **Piyush Sharma**
* **Aryan Kumar**
* **Indrani Rabha**

![Team Photo](https://res.cloudinary.com/dfll8qs0d/image/upload/v1783240441/irrigo_team_photo_vzfyn7.jpg)

We are the Team IRRIGO, passionate about leveraging technology for sustainable agriculture. Our collective expertise in IoT, software development, and hardware engineering enabled us to bring this project to life during Hacksagon 2026.

Special thanks to the Hacksagon 2026 organizers and judges for their insightful feedback and recognition.

