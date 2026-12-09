# SweetScan: Experimental Optical Glucose Monitor

An academic prototype exploring optical sensing as a non-invasive glucose estimation concept, with an Arduino device, LCD, and web dashboard.

![SweetScan hardware during a scan](../images/sweetscan-scan.jpg)

## My contribution
Built the device hardware and software, plus the web application used to initiate scans and view stored records.

## How it works
The device connects to a computer. A user opens the website, starts a scan, and places a finger on the MAX30102 sensor. The device displays a result on the LCD and sends scan information to the web app, where records are stored in MySQL managed with phpMyAdmin.

## Hardware and tools
Arduino Uno, MAX30102 optical sensor, LCD, custom enclosure, Arduino IDE, website hosting, PHP, MySQL, phpMyAdmin.

## Outcome and limitation
The project received a perfect score from the evaluation panel. The glucose estimates were inaccurate. This was an experimental academic prototype, not a validated medical device; readings must not be used for health decisions.

## Files and privacy
Original source code is unavailable. Before publishing photos, crop or blur visible login addresses, account names, and identifying details. Do not publish credentials or real health data.

## Resume bullet
Built an Arduino Uno and MAX30102 prototype with LCD output and PHP/MySQL web dashboard for recording experimental scans; documented the accuracy limitation.
