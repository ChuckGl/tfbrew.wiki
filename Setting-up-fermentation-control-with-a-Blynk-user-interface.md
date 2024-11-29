# Overview

The quality of a brew is heavily impacted by the quality of temperature regulation.  While you can make a brew a beer at ambient room temperatures.  The ability to regulate the fermentation temperatures greatly improves quality and taste.

TFDeux can be used to control a fridge used as a fermentation chamber. With the addition of a heating element in the fridge, you can further control temperatures for diacetyl rests or thermotolerant yeast for example.

We describe what hardware is needed and how to configure TFDeux (as provided here).

# Hardware needed

* Fridge you can fit your fermenter into.
* Heating element.
* Raspberry Pi with latest Raspberry Pi OS.
* [Tilt Hydrometer](https://tilthydrometer.com/) to measure gravity as the fermentation progresses.
* A DS18b20 one-wire temperature probe to measure the fridge temperature.
* To turn the fridge and heater on and off, TPLink socket HS-100 or HS-110](https://www.tp-link.com/uk/products/details/cat-5258_HS100.html).
 
## Optional hardware
Most, maybe all plugins from TFBrew may be supported but probably require forking TFDeux and modifying the code provided here.

# Hardware setup

## Sensors

### Tilt
All models of tilt are supported (Tilt, Tilt Pro, Tilt Pro Mini). Determine your tilt color, drop it into your fermentation vessel and go.  Give the tilt about 10-15 minutes to stabilize. Using the Tilt Phone app, get your starting gravity as well as any temperature or gravity calibrations offsets needed.
```yaml
sensors:
  - TiltYellow:
      plugin: TiltSensor
      color: Yellow        # Color of the Tilt sensor
      tempclbr: 0          # Temperature calibration offset
      gravclbr: 0          # Gravity calibration offset
      startgrav: 1.0612    # Starting gravity value
      sendtime: 10         # Time (in seconds) between sending data updates
```

### One-wire sensor
Connect your one-wire sensor to the GPIO pins of the Raspberry Pi. The Linux driver assumes that the sensor data line is connected to GPIO pin 4. Make sure you have set up your Raspberry Pi as described in [[Plugins#w1sensor]].

```yaml
sensors:
  - Onewire:
      plugin: W1Sensor
      id: 28-3ce1e380c8b2  # Unique ID for the 1-Wire sensor
      pollInterval: 30     # How often (in seconds) to poll the sensor
      sendtime: 10         # Time (in seconds) between sending data updates
```


## Actor
### TPLink WiFi socket

Plug your fridge into the TP-Link socket and then have the TFDeux software control it over the network. No wiring needed.
The risk is that if your WiFi isn't stable, the TFBrew will loose connection to the socket and can't controll your fridge or heater.

Set up your TPLink socket using the Kasa app. You then need to find the IP address of your HS-100/HS-110 socket. This is probably easiest to do by logging into your WiFi router and seeing which IP address has been given to it.

You can configure this in the config.yaml file like this

```yaml
actors:
  - Heating:
      plugin: TPLinkActor   # TPLink actor for heating
      ip: 192.168.111.2     # IP address of the TPLink device controlling heating
```

## Controller

The TFDeux software comes with a logic plugin called Hysteresis. This is suitable for controlling the temperature via TP-Link. You can set a desired temperature and an allowed deviation from it before the fridge or heater is turned on or off.

Note that temperatures change slowly and that the temperature will continue to change after you have turned the fridge on or off. Your over and undershoot will be more than you set it too. Experiment with water in your fermenter to find good settings.

```yaml
controllers:
  - Fridge:
      plugin: HysteresisLogic
      logicCoeffs:
        allowedOvershoot: 0.4  # How much temperature can rise above setpoint before action is taken
        allowedUndershoot: 0.4 # How much temperature can drop below setpoint before action is taken
        keepCold: yes          # Keep the fridge cold
      actor: Cooling           # The actor controlling cooling
      sensor: TiltYellow       # The sensor providing temperature data
      initialSetpoint: 55.0    # Initial setpoint temperature in Fahrenheit
      initialState: on         # Initial state of the controller (on/off)

  - Heater:
      plugin: HysteresisLogic
      logicCoeffs:
        allowedOvershoot: 0.4  # How much temperature can rise above setpoint before action is taken
        allowedUndershoot: 0.4 # How much temperature can drop below setpoint before action is taken
        keepHot: yes           # Keep the heater on to maintain warmth
      actor: Heating           # The actor controlling heating
      sensor: TiltYellow       # The sensor providing temperature data
      initialSetpoint: 50.0    # Initial setpoint temperature in Fahrenheit
      initialState: off        # Initial state of the controller (on/off)
```

# Configuration file

The setup described above is collected here in a single file.

```yaml
# Log level for console and log file output
consoleLoglevel: WARNING
logLevel: INFO

# Enable/disable Web UI and set port
port: 8080
enableWebUI: True

sensors:
  - Onewire:
      plugin: W1Sensor
      id: 28-3ce1e380c8b2  # Unique ID for the 1-Wire sensor
      pollInterval: 30     # How often (in seconds) to poll the sensor
      sendtime: 10         # Time (in seconds) between sending data updates

  - TiltYellow:
      plugin: TiltSensor
      color: Yellow        # Color of the Tilt sensor
      tempclbr: 0          # Temperature calibration offset
      gravclbr: 0          # Gravity calibration offset
      startgrav: 1.0612    # Starting gravity value
      sendtime: 10         # Time (in seconds) between sending data updates
      
actors:
  - Cooling:
      plugin: TPLinkActor   # TPLink actor for cooling
      ip: 192.168.1.1     # IP address of the TPLink device controlling cooling

  - Heating:
      plugin: TPLinkActor   # TPLink actor for heating
      ip: 192.168.1.2     # IP address of the TPLink device controlling heating

controllers:
  - Fridge:
      plugin: HysteresisLogic
      logicCoeffs:
        allowedOvershoot: 0.4  # How much temperature can rise above setpoint before action is taken
        allowedUndershoot: 0.4 # How much temperature can drop below setpoint before action is taken
        keepCold: yes          # Keep the fridge cold
      actor: Cooling           # The actor controlling cooling
      sensor: TiltYellow       # The sensor providing temperature data
      initialSetpoint: 55.0    # Initial setpoint temperature in Fahrenheit
      initialState: on         # Initial state of the controller (on/off)

  - Heater:
      plugin: HysteresisLogic
      logicCoeffs:
        allowedOvershoot: 0.4  # How much temperature can rise above setpoint before action is taken
        allowedUndershoot: 0.4 # How much temperature can drop below setpoint before action is taken
        keepHot: yes           # Keep the heater on to maintain warmth
      actor: Heating           # The actor controlling heating
      sensor: TiltYellow       # The sensor providing temperature data
      initialSetpoint: 50.0    # Initial setpoint temperature in Fahrenheit
      initialState: off        # Initial state of the controller (on/off)

extensions:
  - web:
      plugin: SimpleWebView
      endpoints:
        - enable               # Endpoint to enable/disable the system

connections:
  - web.enable => Fridge.state        # Web UI to control Fridge state

```

