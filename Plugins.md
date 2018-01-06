# Sensors

## W1Sensor
```
  - KettleTemperature:
      plugin: W1Sensor
      id: 10-000803628fd8
      offset: 1.2
```
## TiltSensor
```
  - Tilt:
      plugin: TiltSensor
```

## DummySensor
```
  - FakeKettleTemperature:
      plugin: DummySensor
      fakeTemp: 67.0
```
# Actors

## GPIOActor
```
   - Heater:
       plugin: GPIOActor
       gpio: 18
       pwmFrequency: 2
```
## TPLinkActor
```
  - Fridge:
      plugin: TPLinkActor
      ip: 192.168.1.65
```

## DummyActor
```
  - FakeHeater:
      plugin: DummyActor
```

# Process Logic

## PIDLogic
```
  - KettleController:
      plugin: PIDLogic
      logicCoeffs:
        p: 50
        i: 2
        d: 10 
      actor: Heater
      sensor: KettleTemperature
      initialSetpoint: 23
      initialState: off
```

## HysteresisLogic
```
  - FermentationFridge:
      plugin: HysteresisLogic
      logicCoeffs:
         foo: bar
      actor:  Compressor
      sensor: FridgeTemp
      initialSetpoint: 4
      initialState: on
```

# Extensions

## BlynkLib
```
  - blynk:
      plugin: BlynkLib
      server: blynk-cloud.com
      port: 8442
      token: 44507547b645451ba1e233984d00b234
```

## SimpleWebView
```
  - webView:
      plugin: SimpleWebView
```
