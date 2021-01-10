Because of the limited Memory (RAM) and lack of a garbage collector I am avoiding using Strings and other Class / functions that cause memory fragmentation the WX download needs 30000 bytes of continuous memory to succeed so if it is not going to change put it in eeprom.

The *.h files are not really 'c' style header files they started as .ino then a change, update and/or something I did to the Arduino IDE broke that. Renaming the files to something else like .txt the Arduino editor ignored them. The workaround was to use the .h extension and as a bonus the compiler now assembles them in order of the #include not alphabetically. 

Code should compile as is by putting all files in the WX_LED_Sectional folder using the Arduino IDE with included Libraries: 
 - ESP8266mDNS
 - ESP8266WebServer
 - ESP8266WiFi
 - FastLED

Breakdown of files
  WX_LED_Sectional.ino   Main Arudino sketch with Setup and Loop
  WX_LED_Sectional.h     Support for Main
  setup.h                Individual Setup functions 
  LEDString.h            LED string and associated functions
  metars.h               WX download 
  utilities.h            My utilities functions designed to limit memory usage

Unique information related to you're map
  credentials.h          WiFi name and password
  user_settings.h        Location settings METAR Stations ID, number of LEDS etc

For the Web pages
  rootPage.h             Home page ie http://wx_sectional.local/
  stationPage.h          Station / Button table page 
  testPage.h             Calls for the ID and test function  
  notFoundPage.h         404 Message
