# Installation

The TFDeux is intended for and tested on a Raspberry Pi (RPi).  It has also been testing using the Raspberry Pi Official 7" Touchscreen. Testing was performed using the November 19, 2024 version of the Raspberry Pi OS.

If you are familiar with setting the Raspberry Pi OS, feel free to skip to Downloading Section.

[Download Raspberry Pi OS](https://www.raspberrypi.com/software/) and read through the [installation guide](https://www.raspberrypi.com/documentation/computers/getting-started.html) for install.


## Post Installation

After your Raspberry Pi is up and running, log into your RPi. You will need command line access via SSH or terminal to complete the installation.

First, update and upgrade your RPi:
```
sudo apt update
sudo apt full-upgrade
```
and install the Bluetooth development library so you can install the python pybluez module later
```
sudo apt-get install libbluetooth-dev
```
You will also need to install git and pip3 
```
sudo apt-get install git python3-pip
```
## Downloading software

Clone the TFDeux repository, as the pi user (default)
```
cd ~
git clone https://github.com/ChuckGl/tfdeux.git
cd tfdeux
git checkout tfdeux
```
You should now have a directory `tfdeux` in the pi users home directory.

## Setup the python virtual environment.
Virtual environment is required for newer Raspberry Pi OS versions. See link for more. https://www.raspberrypi.com/documentation/computers/os.html#python-on-raspberry-pi
```
cd ~/tfdeux
python3 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt
```

A file called `requirements.txt` can be found in the `tfdeux/` directory. By running the following command, the needed python modules will be installed
```
cd ~/tfdeux
sudo pip3 install -r requirements.txt
```

# Configuration

TFDeux is configured by editing the `config.yaml` file. Like the filename suggests, this is a [YAML style](https://en.wikipedia.org/wiki/YAML) configuration file.

The configuration parameters for all plugins for components can be found on the [[Plugins]] page.

## Structure of the configuration file
The structure of the `config.yaml` file is a
* list of all sensors with their configuration parameters
* list of all actors with their configuration parameters
* list of all controllers with their configuration parameters
* list of all extensions with their configuration parameters
* list of all connections between components

The name of each component should be preceded by a `-` and followed by a `:`. The configuration for that component should be indented under the name.
Each component needs to have a [[plugin]], configured with the `plugin: ...` parameter.
Struture of the configuration YAML file is as follows
```
sensors:
  - TempSensor1:
      plugin: ...
      ...
  - TempSensor2:
  ...

actors:
  - Cooling:
      plugin: ...
      ...
  - Heating:
      plugin: ...
      ...
  ...

controllers:
   - Fridge:
      ...
   - Heater:
      ...
  ...

extensions:
   - Web:
      plugin: ...
       ...
   - Blynk:
      ...

connections:
  - TempSensor1.temperature=>Web.temp
  - KettleController.power=>blynk.v1
  ...
```

## Connection between components

## Running TFBrew

### Running from the command line

For testing purposes it is best to run TFBrew from the command line.
In your tfbrew directory, issue the command
```
python3 tfbrew.py
```

### Automatic start on boot

Raspian uses the [systemd startup and service manager](https://en.wikipedia.org/wiki/Systemd). To enable automatic startup on boot
```
sudo cp tfbrew.service /etc/systemd/system/
```
then enable automatic start by
```
sudo systemctl enable tfbrew
```
You can also start and stop tfbrew from the command line by
```
sudo services tfbrew stop
sudo services tfbrew start

```

