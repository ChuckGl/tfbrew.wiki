# Using Blynk as a front end

## Example setups of Blynk

![Values of sensors and actors shown as numbers and graphs](https://github.com/hrafnkelle/tfbrew/blob/master/img/fermentationBlynk.png)

connections:
```
    - FridgeTemp.temperature=>blynk.v0
    - AmbientTemp.temperature=>blynk.v1
    - Compressor.power=>blynk.v2
    - Tilt.temperature=>blynk.v3
    - Tilt.gravity=>blynk.v4
    - Tilt.brix=>blynk.v5
```