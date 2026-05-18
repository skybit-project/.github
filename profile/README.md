# SkyBit

SkyBit is a real-time IoT circuit control project built around an ESP8266 NodeMCU module, an RGB LED module, and an I2C OLED screen. The system allows a user to control physical hardware from a professional web dashboard through a backend API and WebSocket communication.

The project demonstrates a complete end-to-end IoT workflow: a frontend web application sends control settings to a backend API, the API manages the device state, and the ESP8266 receives live updates to control the LED color and OLED display text in real time.

## Overview

SkyBit connects three main layers:

1. **Hardware Layer**  
   An ESP8266 NodeMCU controls an RGB LED module and an OLED screen.

2. **API Layer**  
   A Node.js backend API stores the current device state and broadcasts real-time updates using WebSocket.

3. **Web Application Layer**  
   A clean, professional dashboard allows the user to change the LED color, screen text, display mode, and animation speed.

## Main Features

- Real-time RGB LED color control.
- OLED screen text display.
- Static and scrolling screen modes.
- Adjustable OLED animation speed.
- Adjustable OLED text size.
- WebSocket-based live communication.
- REST API for state management.
- Device heartbeat and connection status tracking.
- Professional light-theme web dashboard.
- End-to-end hardware, backend, and frontend integration.

## System Architecture

```text
Web Dashboard
     |
     | REST API / WebSocket
     v
Backend API
     |
     | WebSocket
     v
ESP8266 NodeMCU
     |
     | GPIO + I2C
     v
RGB LED Module + OLED Screen
