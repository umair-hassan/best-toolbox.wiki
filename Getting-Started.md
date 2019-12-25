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

Using the same procedure you can add as many sessions as required.

Right click on the sessions's listbox would allow you to delete, copy, moveup or movedown, or load parameters for previously saved measurements. 

BEST Toolbox has integrated session management in its workflow. This reason behind this module of session management is to keep the data per subject as much consolidated as possible. For an instance, if an experiment requires the same subject to undergo through three different sessions (either on different days or different kind of interventions), then with this session management tool of BEST Toolbox, the data collection process would remain consolidated and would also facilitate the within subject analysis on the go. 

