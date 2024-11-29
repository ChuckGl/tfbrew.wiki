The TFDeux system is composed of sensing, decision making, acting and displaying components.
The sensing is implemented with Sensor plugins.
The decision making is implemented with Logic plugins.
The acting is implemented with Actor plugins.
Displaying is implemented for the Web interface or [Blynk](http://www.blynk.io/).

# Sensors

TFDeux support various sensors, such as temperature and specific gravity, used by Controllers and Logic to create behaviour in a system. They can also be connected to e.g. user interface extensions to display measurements.


## W1Sensor
The W1Sensor plugin reads the temperature values from ds18b20 one-wire sensors. To use it you need to have a one-wire sensor installed and configured in the Raspberry Pi (RPi). 

The W1Sensor emits event on an endpoint called `temperature`.

Example config:
```
  - Onewire:
      plugin: W1Sensor
      id: 28-3ce1e380c8b2  # Unique ID for the 1-Wire sensor
      pollInterval: 30     # How often (in seconds) to poll the sensor
      sendtime: 10         # Time (in seconds) between sending data updates
```
Example connections:
```
  - Onewire.temperature=>blynk.v4
```

## TiltSensor
The TiltSensor reads temperature and gravity from a [wireless Tilt Hydrometer](https://tilthydrometer.com/). Tilt Pro, Tilt Pro Mini, and original Tilt are all supported.  It uses the iBeacon protocol over Low Power Bluetooth. You will need and RPi that supports Bluetooth Low Energy (BLE) or install a BLE USB adapter.

The TiltSensor emits the events 
+ temperature
+ gravity (specific gravity)
+ brix
+ abv (alcohol by volume)
+ atten (apparent attenuation)
+ ograv (starting or original gravity from config.yaml)

```
  - TiltYellow:
      plugin: TiltSensor
      color: Yellow        # Color of the Tilt sensor
      tempclbr: 0          # Temperature calibration offset
      gravclbr: 0          # Gravity calibration offset
      startgrav: 1.0612    # Starting gravity value
      sendtime: 10         # Time (in seconds) between sending data updates
```
Example connections:
```
  - TiltYellow.gravity=>web.gravity

```

## DummySensor
The DummySensor generates fake temperature data. Its main purpose is for testing and developing without needing any actual hardware. 
It emits temperature, gravity or both depending on the type of DummySensor specified in the configuration parameter plus a random value.
```
- FakeTilt:
      plugin: DummySensor 
      # Simulates a Tilt sensor with both temperature and gravity
      type: tilt
      fakeTemp: 60         # Fake temperature reading for the simulated Tilt sensor
      fakeGravity: 1.065    # Fake gravity reading for the simulated Tilt sensor

  - FakeTemp:
      plugin: DummySensor
      # Simulates a thermometer sensor that provides only temperature
      type: thermo
      fakeTemp: 50         # Fake temperature reading for the simulated thermometer

  - FakeHydro:
      plugin: DummySensor
      # Simulates a hydrometer that provides only gravity
      type: hydro
      fakeGravity: 1.055    # Fake gravity reading for the simulated hydrometer
```
Example connections:
```
  - FakeTemp.temperature=>web.temperature
  - FakeHydro.gravity=>web.gravity
```
# Actors

## TPLinkActor
The TPLinkActor uses a WiFi controlled mains power socket as an actor. It has been tested with the [TP-Link HS100] and [TP-Link HS110] sockets.  It may work with newer models but has not been tested.

The actor is used to turn the socket on and off. This can be used to control a fridge, cooling belt, heater, or glycol pump.

You will need to know the IP the socket has on your local network (it does not use the Kasa Cloud to communicate). 

```
  - Cooling:
      plugin: TPLinkActor
      ip: 192.168.1.65
```
The TPLinkActor responds to events on endpoint `state`.  The endpoint references the controller the actor is assigned to, not the actor.
Endpoint `state` will turn it on if the event is 1 and off if the event is 0.

Example connections:
```
  - Fridge.state=>web.state
```

## DummyActor
The DummyActor is just used for testing and development without the need for any actual hardware. It just prints out the events it receives on its `state` endpoint.

```
  - Cooling:
      plugin: DummyActor    # A dummy actor for cooling; replace with actual actor if needed
```
The DummyActor responds to events on endpoint `state`.  The endpoint references the controller the actor is assigned to, not the actor.
Endpoint `state` will turn it on if the event is 1 and off if the event is 0.

Example connections:
```
  - Fridge.state=>web.state
```

# Process Logic
Process logic (Logic components) are always used together with a Controller. A Controller always has a logic plugin, actor and sensor.
The logic plugin is configured with the `logicCoeffs` parameters.

## HysteresisLogic
The HysteresisLogic is a simple on/off control. It tries to maintain a temperature around a setpoint by ensuring the temperature does not go above the setpoint + allowed overshoot and not below setpoint + allowed undershoot.

HysteresisLogic determines if it needs to actively maintain temperature by cooling or heating via the `keepCold` or `keepHot` parameters (yes/no). The `keepCold` is used with cooling controllers and `keepHot` is used with heating controllers.
```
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

# Extensions

## BlynkLib
Blynk has been tested but due to the change in pricing it is not getting any further development. Given the frequency of updates, use of Blynk requires the higher pricing tier. It is a great tool otherwise.
```
  - blynk:
      plugin: Blynk
      server: blynk.cloud
      token: <insert your token>
```

Example connections:
```
  - Heater.allowedOvershoot=>blynk.v15 
  - blynk.v8=>Fridge.setpoint
```
Blynk connections can be two way for sending updates from the Blynk interface as shown above.

## SimpleWebView
```
  - webView:
      plugin: SimpleWebView
      endpoints:  
        - enable
```
With this plugin you can visit http://yourip:8080/simpleview and see a json coded view of the events sent to it.
The `endpoints` list is optional. It creates URL endpoints to use a webclient to set values through sending events with PUT requests.

When using SimpleWebView you set up connections like
```
connections:
  - webView.enable=>KettleController.state
  - Heater.power=>webView.heaterpower
```
You need to register the `enable` as an endpoint to be able to PUT a value on http://yourip:8080/enable
As an example, this curl command can send 1 to the enable endpoint, resulting in KettleController being turned on in the example above
```
curl -X PUT http://localhost:8081/enable -d '1'
```

The `webView.heaterpower` will be created automatically when an event with that name is received by the plugin.


