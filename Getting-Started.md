# Overview
This section is divided into following sub-sections:
* Launching BEST Toolbox
* Adding Experiment & Subject
* Adding Sessions
* Adding Measurements
* Summary

## Launching BEST Toolbox
Once all the required toolboxes and BEST Toolbox repository has been added to MATLAB path, launching BEST Toolbox is as simple as typing the following command in MATLAB command window:

`BEST`

Once the command is entered a full screen resize-able GUI will popup infront of MATLAB window as shown in following figure.
![](https://github.com/umair-hassan/BEST-Toolbox/blob/pre-release-0.1/Documentation/BESTgui.png)

## Adding Experiment & Subject
Once the BEST Toolbox GUI has been launched the next steps are to add the Experiment Title and Subject Code in the text fields available on the GUI. The title you will enter here will be used as a reference to store the data in your current directory for this particular experiment. The stored data can also be populated again in a fresh GUI window by just click the upload button and navigating it to that particular file. 

Note that the Experiment Title and Subject Codes are both strings that your Operating System (OS) would allow as a name of folder or file, otherwise you are prompted to change the names by BEST Toolbox.

## Adding Sessions
In order to add the session, just type the name of the session which could be any meaningful string and click on the + button on the right to the "Session Title" field so that it will get entered in a listbox available below. 

-Using the same procedure you can add as many sessions as required.

-Right click on the sessions's list box would allow you to:
* Delete 
* Copy
* Paste
* Moveup
* Movedown

any particular session.

-BEST Toolbox has integrated session management in its workflow. This reason behind this module of session management is to keep the data per subject as much consolidated as possible. For an instance, if an experiment requires the same subject to undergo through three different sessions (either on different days or different kind of interventions), then with this session management tool of BEST Toolbox, the data collection process would remain consolidated and would also facilitate the within subject analysis on the go. 

## Adding Measurements
In order to add the measurements (which are ineffective all the basic functions such as MEP measurement etc), just click on the drop-down menu next to the "Select Measure" text and then select any measurement or intervention you want to perform. Currently the available measures are:
* Motor Hotspot Search
* Motor Threshold Hunting
* MEP Measurements
* MEP Stimulus-Response Curve 
* EEG triggered Stimulation
* ERP Measurements
* TEP Measurements
* rTMS Interventions
* resting-state EEG Analysis

Then click on the + button on the right to the "Select Measure" field so that it will get entered in a list box available below. 

-Using the same procedure you can add as many sessions as required.

-Right click on the Protocol's list box would allow you to:
* Delete 
* Copy
* Paste
* Moveup
* Movedown
* Load Results (if previous results are available)

any particular session.

## Summary
Once the Experiment, Subject Code, Sessions and Measures are populated the GUI will look like as following figure. The selected session and measurement is highlighted in blue color and their stimulation or experimental parameters to be filled in by user are shown on the right panel. 
![](https://github.com/umair-hassan/BEST-Toolbox/blob/pre-release-0.1/Documentation/getting_started_02.png)

Dedicated documentation pages are available for instructions to fill out the stimulation or experimental parameters in this wiki. 




