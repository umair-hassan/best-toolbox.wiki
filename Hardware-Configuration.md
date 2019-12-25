# Overview
This section is divided into following sub-sections:
* Launching Hardware Configuration Panel
* Adding Output Devices (Host PC Controlled)
* Adding Output Devices (BOSS Box Controlled)
* Adding Input Devices (BOSS Box Controlled)
* Adding Input Devices (FieldTrip Buffer Controlled)
* Summary
## Launching Hardware Configuration Panel
A "Hardware Configuration" named button is available on the main menu of GUI. Clicking it would lead you towards the 
Hardware Configuration Panel which will look like a following figure.
![](https://github.com/umair-hassan/BEST-Toolbox/blob/pre-release-0.1/Documentation/3.hardware_configuration_1.png)

## Adding Output Devices (Host PC Controlled)
You can allow BEST Toolbox to use your host PC to control the stimulation devices (output devices). Use the following pairs of parameters in order to allow so:
1. Device Type: Select Output Device from drop down menu
1. Select Device: Select your device manufacturer from the given list of devices
1. Device Reference Name: Give any meaningful reference name to your device
1. COM Port Address: Connect the stimulation device to your Host PC using a serial COM cable and give the address of COM port here e.g. 'COM1'
1. Add Button: Click on the add button at the bottom and the device will be shown on the left list box

The overall populated panel in this case would look like as shown in figure below.
![](https://github.com/umair-hassan/BEST-Toolbox/blob/pre-release-0.1/Documentation/3.hardware_configuration_2.png)

## Adding Output Devices (BOSS Box Controlled)
You can allow BEST Toolbox to use your BOSS Box to control the stimulation devices (output devices). Use the following pairs of parameters in order to allow so:
1. Device Type: Select Output Device from drop down menu
1. Select Device: Select your device manufacturer from the given list of devices
1. Device Reference Name: Give any meaningful reference name to your device
1. COM Port Address: Connect the stimulation device to your Host PC using a serial COM cable and give the address of COM port here e.g. 'COM1'
BOSS Box Output Port: Port number that is connecting the Boss Box trigger output to your stimulation device trigger input e.g. 1
BOSS Box Input Port: Port number that is connecting the Boss Box trigger input to your stimulation device trigger output e.g. 1
1. Add Button: Click on the add button at the bottom and the device will be shown on the left list box

The overall populated panel in this case would look like as shown in figure below.
![](https://github.com/umair-hassan/BEST-Toolbox/blob/pre-release-0.1/Documentation/3.hardware_configuration_3.png)

## Adding Input Devices (BOSS Box Controlled)
You can allow BEST Toolbox to use your BOSS Box to take input from the recording system (input devices). Use the following pairs of parameters in order to allow so:
1. Device Type: Select Input Device from drop down menu
1. Select Device: Select your device manufacturer from the given list of devices or FieldTrip buffer
1. Device Reference Name: Give any meaningful reference name to your device
1. Protocol File Name: Give the name of Protocol file available in MATLAB's current directory. This file is used to extract the channel names being streamed from your recording device. 
1. Add Button: Click on the add button at the bottom and the device will be shown on the left list box

The overall populated panel in this case would look like as shown in figure below.
![](https://github.com/umair-hassan/BEST-Toolbox/blob/pre-release-0.1/Documentation/3.hardware_configuration_4.png)


## Adding Input Devices (FieldTrip Buffer Controlled)
You can allow BEST Toolbox to use your FieldTrip real-time Buffer to take input from the recording system (input devices). Use the following pairs of parameters in order to allow so:
1. Device Type: Select Input Device from drop down menu
1. Select Device: Select your device manufacturer from the given list of devices or FieldTrip buffer
1. Device Reference Name: Give any meaningful reference name to your device
1. Hose Name: Type the Host name or IP address in use. e.g. localhost
1. Port Address: The port address used to stream the real-time buffer. e.g. 2222
1. Channel Labels: The channel labels can be typed in as a row vector e.g. 1:16 or {'A','B','C'} or {'C3','FCz'} etc
1. Block Size: Block size of a Field trip buffer e.g. 500 samples
1. Sampling Rate: Sampling rate in hertz e.g. 1000 Hz
1. Add Button: Click on the add button at the bottom and the device will be shown on the left list box

The overall populated panel in this case would look like as shown in figure below.
![](https://github.com/umair-hassan/BEST-Toolbox/blob/pre-release-0.1/Documentation/3.hardware_configuration_5.png)

