BATTERION - real monitoring system

software/      Python server: receives readings from devices, stores them (SQLite), checks each
               battery against ITS OWN limits (from vehicles.json), AI check, serves the 3D app
twin/          Three.js 3D battery + live monitor page (served by the server)
esp32/         Arduino code for the real device (ESP32 + INA219 + DS18B20)
twin_only/     Old simple version, no Python (double-click index.html)

RUN (test without hardware)
  Terminal 1:  cd software
               pip install -r requirements.txt
               python app.py                    -> leave running
  Terminal 2:  cd software
               python device_simulator.py       -> pretends to be the battery device
               (type: overheat / voltage / current / imbalance / normal  + Enter)
  Browser:     http://127.0.0.1:5000  -> pick vehicle -> Start live monitoring

DEMO FEED: if no real device is sending, Start uses a built-in demo battery for ANY vehicle (also registered ones) - no
  simulator needed. Pick the 'Demo:' scenario next to Start. Real device data takes over automatically. BATTERION_DEMO=0 turns it off.

RUN WITH REAL HARDWARE
  1. Put your PC and the ESP32 on the same WiFi.
  2. Find your PC's IP (Windows: ipconfig). Put it in SERVER_URL in esp32/battery_monitor.ino.
  3. Upload the sketch. Run  python app.py  (allow it through Windows Firewall when asked).
  4. Open the page, pick BENCH-001, Start live monitoring.

ADD YOUR OWN BATTERY: edit software/vehicles.json (id, chemistry, series_cells, capacity_ah,
max_current_a, device_key). Safe limits are worked out automatically.

REGISTER A CUSTOMER VEHICLE: on the page click "+ Register vehicle" (manufacturer, model, registration no., battery serial,
  BMS serial, battery type, capacity in kWh). It is saved in software/vehicles_registered.json and shows the device key
  to put in the ESP32 / simulator (SERVER key). Pack size (cells in series) is estimated from the kWh.
3D VIEWS: buttons 3D / Top / Bottom / Front / Side, Exploded, Sealed case. The hottest cell turns red as temperature rises.
