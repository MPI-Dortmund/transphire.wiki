# Start TranSPHIRE

To start TranSPHIRE, type in the terminal:

`transphire`

If TranSPHIRE is not started for the first time, the settings of the last closed session or started TranSPHIRE run are saved and can be loaded.  
TranSPHIRE asks you, if the default settings should be loaded or not.

The recommendation is:  
If one wants to start a new run, load the default settings.  
If the GUI is started for a continuation or for monitoring, load the previous settings.

# Setup a session

The general procedure is as follows:

1. Mount necessary mount points
2. Specify all settings
3. Specify users for notifications
4. Press the ***Start*** button
5. Visualize the results

## Mount tab

Mount all necessary mount points that are required for the run.

In our case, we have different file servers for our cluster and one backup server.
The user mounts the file server that contains the home directory, the backup server and the microscope's camera pc.

## Settings tab

Specify all necessary settings to make each program work.  
For the meaning of each settings, please refer to the programs manual.

In addition to the external program settings, there is another option in the ***Motion*** tab under ***Frames***.  
Here, one can specify a sub-range of frames that will be averaged to a motion corrected and dose unweighted average image.