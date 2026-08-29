# NaviShield-Obstacle-Avoid-Navigate
🛡️ Navishield

### Your Intelligent Road Guardian for Micro-Hazard Detection & Smart Rerouting

Navishield is a *low-cost IoT and Edge-AI road safety system* which detects the small hazards in road like *nails, pins, broken glass, debris and potholes* before they become a problem.

Combining the power of *road surveillance through camera, distance sensing, GPS, real time alerts and smart navigation*, Navishield will help the drivers to avoid road hazards.

 🎯 Problem Statement

Current navigation systems are focused on providing the *navigation information about traffic, route and road conditions* but have very little awareness of small hazards present in the road.

## Key problems:

* 🚧 Small hazards like nails, glass, debris etc are very difficult to detect.
* 🛞 Two wheelers, bicycles and e-rickshaws are highly prone to road hazards.
* 💰 Advanced ADAS systems are expensive and generally not available in old vehicles.
* 🚨 Drivers might miss road hazards in time to avoid them.
* 💸 Punctures, tire and wheel damage increases maintenance cost.

*Navishield aims to give an affordable and retrofittable solution for road surface awareness.*

💡 Solution

Navishield makes use of a *vehicle mounted camera and ToF sensor* to monitor road surface continuously.

If a road hazard is detected,
1. The road is analyzed using *Edge AI + sensors*.
2. The hazard is classified as per its nature.
3. An *instant audio-visual alert* is generated for the driver.
4. The approximate GPS coordinates of the road hazard is recorded.
5. This information is fed into the mobile application.
6. Safe route or detour can be suggested if needed.
7. The confirmed road hazards can be fed into the shared road hazard map.

✨ Key Features

* 📷 *Edge-AI Road Detection* - Detects nails, pins, glass, debris and other hazards.
* 📐 *ToF Distance Sensing* - Detects potholes, raised road and any sudden road level change.
* 🚨 *Real Time Alerts* - Buzzer, RGB LED and OLED provide instant road warnings.
* 📍 *GPS Hazard Location* - Approximate GPS coordinates of the road hazards is recorded.
* 🗺️ *Smart Rerouting* - Provides safer route around significant road hazards.
* 👥 *Crowdsourced Road Hazard Map* - Shares verified road hazard information with other users.
* 📱 *Mobile App Integration* - Shows the vehicle status, hazards and navigation information.
* 🔧 *Retrofit Design* - Can be mounted on bicycles, e-rickshaws, two wheelers                                                                                      ## ⚙️ How It Works

Vehicle Movement 
      ↓
Camera & ToF Sensor 
      ↓
Road Surface Scan
      ↓
Hazard Detected? 
   ↙️         ↘️
No           Yes
 ↓             ↓
Continue    Classify Hazard
Scanning        ↓
            Trigger Alert
         (Buzzer + OLED + LED)   
                    ↓
              GPS Location
                    ↓
            Mobile Application
                    ↓
      Safer Route / Alternative
                    ↓
      Hazard Database / Map


### Steps Involved

* Camera -> AI Detection -> ToF Detection -> Hazard Classification -> Alert to Driver -> GPS -> Mobile App -> Re-route*

Basic detection can be done locally in the device, enabling fast alerts without complete dependence on cloud.

 🛠️ Tech Stack

### Hardware 

* ESP32-CAM - Main controller and camera
* VL53L0X ToF Sensor - Distance and surface detection
* NEO-6M GPS - Location detection
* 0.96" SSD1306 OLED - Status and alert display
* RGB LED - Hazard alert
* Buzzer - Audio alert
* 5V USB / Power Bank - Power source

# Software

* C++ / Arduino Framework / PlatformIO - Firmware development
* Edge AI / TinyML / OpenCV - Hazard detection
* Flutter / React Native - Mobile application development
* React.js + Tailwind CSS - Dashboard Development
* Node.js + Express.js - Backend
* Firebase Firestore - Hazard database
* Bluetooth / Wi-Fi / MQTT - Communication Protocols
* OpenStreetMap + Leaflet.js - Maps

 🌍 Expected Impact

Navishield will help to

* 🛞 Reduce the occurrence of tire punctures due to road obstacles.
* 🚨 Gives time for the driver to take action against hazards.
* 🛺 Better awareness for e-rickshaw and other micro-mobility users.
* 💰 Decrease in cost incurred on vehicle maintenance.
* 🗺️ Provide useful road hazard information.
* 🌐 Creation of a road safety community.

🔮 Future Scope

* 🤖 Better AI models trained on road data.
* 🏛️ Automatic road conditions reports to municipalities.
* 🪖 Integrate with helmet / HUD for two wheeler riders.
* ☁️ AI-based hazard detection, verification on cloud.
* 📊 AI-based road quality and hazards predictions.
* 🚘 Integration with various vehicles and navigation systems.

 🚀 Innovation

Unlike conventional navigation systems, which mainly focus on where to drive, Navishield focuses on understanding **what is physically present on the road.


Combination of:

* Edge AI + Road Surface Sensing + GPS + Real-Time Alerts + Smart Rerouting + Crowdsourced Hazard Mapping 

 👥 Applications

Navishield can be used for

* 🛺 E-rickshaws 
* 🚲 Bicycles
* 🏍️ Two wheelers
* 🚗 Cars
* 🚚 Delivery Vehicles

 🛡️ Navishield

Protecting Every Wheel, Securing Every Journey.
