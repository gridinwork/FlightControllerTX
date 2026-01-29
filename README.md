# FlightControllerTX

FlightControllerTX is a telemetry transmitter that simulates a flight controller by collecting data from onboard sensors and sending it over RF24 to a receiver. It cycles through multiple sensor streams (GPS, IMU, barometer, thrust, RPM, and analog inputs) and packs them into compact telemetry frames.

![Photo](images/1.PNG "Photo")

Video: https://youtu.be/_tuZxJ3qKRI

## What It Does
- Reads sensor values from IMU, barometer, GPS, thrust sensor, and tachometer.
- Sends telemetry packets to the RF24 receiver at a fixed interval.
- Cycles through sensor types to cover all fields with a small payload.
- Provides a reference transmitter to test the RX telemetry display/logger.

## Telemetry Fields (from code)
- Orientation: `x`, `y`, `z`, `pitch`, `roll`, `yaw`
- GPS: `latitude`, `longitude`, `time`, `date`
- Environment: `temperature`, `pressure`, `humidity`, `altitude`
- Propulsion: `rpm`, `thrust`
- Analog inputs: `air` (wind), `power` (acc)

## Sensors & Modules
- nRF24L01+ RF module (RF24 library)
- MPU6050 IMU (gyro/accelerometer)
- BME280 environmental sensor
- TinyGPS module
- HX711 load cell amplifier (thrust)
- Tachometer input

## Build Notes
- PlatformIO project (`platformio.ini` included).
- Default RF24 pins: `CE_PIN=49`, `CSN_PIN=53`.
- The payload is a `DataPackage` with `sensor`, `valInt`, `valLong`, `valFloat`.

## How It Works (Summary)
1. Sensor data is sampled and normalized.
2. Each cycle selects one sensor group and fills the payload fields.
3. The packet is sent over RF24 at the configured interval.
4. RX displays and logs the stream as it arrives.