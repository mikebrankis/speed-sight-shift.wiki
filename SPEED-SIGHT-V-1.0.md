# # SpeedSight: Smart Glass Trigger for Speed Camera Detection

![](https://ridesounds.com/wp-content/uploads/2025/07/1000013646-1024x1024.jpg)

SpeedSight is an open-source project that detects nearby speed cameras using GPS and triggers electrochromic smart glass to alert or shield the driver. Designed for use with Raspberry Pi, GPS modules, and PDLC smart film.


---

🚗 Features

🔍 Speed Camera Detection using GPS location and known database/API

🧠 Smart Logic: Activates smart film when within range of a camera

⚡ Relay/MOSFET Control: Sends voltage to smart glass (PDLC/EC)

📡 Compatible with GPS Modules, Raspberry Pi, and custom APIs



---

🧰 Hardware Requirements

Component	Description

Raspberry Pi	Zero, 3B+, 4, or similar
GPS Module	e.g., NEO-6M or USB GPS
Relay Module	5V or 3.3V logic compatible
Smart Glass Film	PDLC / Electrochromic Film (48V driver)
Power Supply	48V DC (with driver), connected via relay



---

🔌 Circuit Diagram

[ Raspberry Pi GPIO17 ]
           |
           V
     [ Relay Module ]
           |
           V
[ 48V Power Driver ] ---> [ Smart Glass Film ]


---

🧠 Software Setup

1. Clone the repository



git clone https://github.com/yourusername/speedsight.git
cd speedsight

2. Install dependencies



sudo apt update
sudo apt install python3-pip gpsd gpsd-clients
pip3 install RPi.GPIO

3. Run the system



python3 speedsight.py


---

💾 Example Code

speedsight.py

import RPi.GPIO as GPIO
import time
import math
import json

RELAY_PIN = 17
GPIO.setmode(GPIO.BCM)
GPIO.setup(RELAY_PIN, GPIO.OUT)

def get_current_location():
    # Placeholder for GPS integration
    return (41.8781, -87.6298)  # Example: Chicago

def haversine(lat1, lon1, lat2, lon2):
    R = 6371
    dlat = math.radians(lat2 - lat1)
    dlon = math.radians(lon2 - lon1)
    a = math.sin(dlat/2)**2 + math.cos(math.radians(lat1)) * math.cos(math.radians(lat2)) * math.sin(dlon/2)**2
    c = 2 * math.atan2(math.sqrt(a), math.sqrt(1-a))
    return R * c * 1000

with open("speed_cameras.json") as f:
    cameras = json.load(f)

try:
    while True:
        lat, lon = get_current_location()
        for cam in cameras:
            dist = haversine(lat, lon, cam["lat"], cam["lon"])
            if dist < 300:
                GPIO.output(RELAY_PIN, GPIO.HIGH)
                print("Speed camera nearby! Glass activated.")
                time.sleep(10)
                GPIO.output(RELAY_PIN, GPIO.LOW)
        time.sleep(5)
except KeyboardInterrupt:
    GPIO.cleanup()


---

🗺 Example speed_cameras.json

[
  { "lat": 41.8781, "lon": -87.6298 },
  { "lat": 40.7128, "lon": -74.0060 }
]


---

🔮 Future Ideas

Live API integration (e.g., Radarbot, TomTom)

Android app with notification listener

Adjustable alert distances

UI feedback (buzzer, LED, HUD)



---

📄 License

MIT License — use, modify, and redistribute freely. Stay legal and ethical.


---

🧠 Attribution

Project by mikebrankis 
Inspired by road safety, automation, and cyberpunk driving interfaces.


---

Would you like a logo, UI concept, or mobile app version added to this page?

