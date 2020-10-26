Welcome to the MonitorKNXRF wiki!

# Notes on first run
* Install sd-daemon `sudo apt-get install libsystemd-dev`
* Install wiring `sudo apt-get install wiringpi`
* Enable SPI `sudo raspi-config nonint do_spi 0`
* Install mosquitto `sudo apt-get install libmosquittopp-dev`


## Config
MQTT Topics
* /home/indoor/<sensorid>/temperature
* /home/indoor/<sensorid>/temperature-target
* /home/indoor/<sensorid>/battery
* /home/indoor/<sensorid>/rssi


## Sensors
| Room | Sensor Id | 
| --- | --- | 
| Extra 1 | 00740240E32B |
| Kontor | 00740260112F |
| Soveværelse | 00740260113C |
| Stor bad | 00740260112E |
| Alrum | 00740260112C |
| Stue | 007402601135 |
| Entre | 00740260112D |
| Brygges | 007402601149 |
| Lille bad | 007402601131 |
| Værelse 1 | 007402601130 |
| Værelse 2 | 0074026009F4 |
| Garage | 00740260114C |
| Extra 2 | 00740240E34B |
| Extra 3 | 00740240E327 |