# IoT-Based Shopping Mall Monitoring Using KiwisIoT

## About the Project

Shopping malls are large commercial spaces where maintaining a comfortable indoor environment is important for visitors, shop owners, and staff. Monitoring temperature and humidity can help understand indoor environmental conditions and support better environment management.

This project demonstrates an IoT-Based Shopping Mall Monitoring System using ESP8266 NodeMCU and a DHT11 temperature and humidity sensor. The system continuously monitors indoor temperature and humidity and evaluates the temperature against a predefined threshold.

The ESP8266 collects the sensor readings and sends them to the KiwisIoT platform through Wi-Fi. Using the KiwisIoT dashboard, users can remotely monitor temperature, humidity, and the environmental status of the shopping mall area.

## Features

- Real-time temperature monitoring
- Humidity monitoring
- High-temperature status indication
- Wi-Fi-based sensor data transmission
- Remote monitoring using KiwisIoT
- Online sensor data visualization

## Hardware Components

- ESP8266 NodeMCU
- DHT11 Temperature and Humidity Sensor
- Breadboard
- Jumper Wires
- USB Cable
- Wi-Fi Connection

## Circuit Connections

### DHT11 Temperature and Humidity Sensor

- VCC – 3.3V
- GND – GND
- DATA – D2

The DHT11 sensor is connected to the ESP8266 NodeMCU to measure the surrounding temperature and humidity.

## Working Principle

The DHT11 sensor measures the temperature and humidity inside the shopping mall monitoring area. The ESP8266 reads the sensor data and compares the temperature with a predefined threshold of 30°C.

When the temperature is below 30°C, the system generates an `ENVIRONMENT NORMAL` status. When the temperature reaches or exceeds 30°C, the system generates a `HIGH TEMPERATURE` status.

The ESP8266 sends the temperature, humidity, and environmental status to KiwisIoT through Wi-Fi. Users can monitor the sensor readings remotely using the online dashboard.

## KiwisIoT Dashboard

The KiwisIoT dashboard is used to visualize the environmental data collected from the shopping mall monitoring system.

The dashboard displays:

- Channel 0 – Temperature (°C)
- Channel 1 – Humidity (%)
- Channel 2 – Environment Status

Temperature and humidity can be displayed using gauge, chart, or numeric widgets, while the environment status can be displayed using a text or status widget.

## Project Tutorial

Hackster.io Tutorial:

https://www.hackster.io/kirusokumar/iot-based-shopping-mall-monitoring-using-kiwisiot-fa8297

## Explore KiwisIoT

I use KiwisIoT to connect my IoT projects with an online dashboard and monitor real-time sensor data remotely.

The platform makes it easier to visualize sensor readings, develop IoT monitoring applications, and connect hardware devices with a cloud-based dashboard.

Website: https://www.kiwisiot.in/

Arduino Library: https://github.com/Kiwistron/KiwisIoT

Example Projects: https://github.com/Kiwistron/KiwisIoT-Projects/tree/main

## Conclusion

This IoT-Based Shopping Mall Monitoring System demonstrates how IoT technology can be used to monitor indoor environmental conditions in commercial spaces.

By combining the ESP8266 NodeMCU, DHT11 temperature and humidity sensor, and KiwisIoT, this project provides a simple remote monitoring solution for shopping mall environments.

The project can be further improved by integrating multiple sensors, air-quality monitoring, occupancy detection, energy monitoring, and smart building automation.
