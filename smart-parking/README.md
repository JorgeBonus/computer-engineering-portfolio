# Smart Parking Slot Monitoring System

Four-slot parking prototype that detects occupied and vacant bays and displays their status in a mobile application.

![Smart Parking prototype and app](../images/smart-parking.jpeg)

## My contribution
- Developed ESP32 firmware for four ultrasonic sensors and per-slot red/green LED indicators.
- Built the React Native application to display slot status, vacant/occupied counts, connection status, and last sync time.
- Connected the ESP32 and app through Firebase Realtime Database and built the monitoring circuit.

## How it works
Each ultrasonic sensor measures distance above a parking bay. Firmware compares the reading with a 7.5 cm threshold, updates its LEDs, and periodically uploads occupancy and distance data to Firebase over Wi-Fi. The app polls Firebase and displays the current bay states.

## Hardware and tools
ESP32, four ultrasonic sensors, red and green LEDs, jumper wires, Firebase Realtime Database, React Native.

## Outcome and limitations
The four-slot prototype worked in demonstration. Cloud updates depend on Wi-Fi. A fixed distance threshold means sensor placement and calibration affect detection.

## Files and security
Original KiCad files are unavailable. Before publishing firmware, replace Wi-Fi credentials with placeholders and secure Firebase rules. Never commit passwords or tokens.

## Resume bullet
Built a four-bay ESP32 parking monitor with ultrasonic occupancy detection, LED indicators, Firebase synchronization, and a React Native app for live slot status.
