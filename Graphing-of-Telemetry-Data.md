This telemetry screen is used for viewing telemetry data that was saved to the SD card. Notice that data logging only occurs when the flight timer is running and SD↑ or SD↓ in my programs. You can view data such as e.g. altitude, receiver battery voltage, and RSSI.

[[https://github.com/jfrickmann/SoarOTX/blob/master/wiki/media/JFgraph.png]]

Use ± or Rotary to change the flight, press ENTER to change the parameter being plotted, and press MENU to view statistics:

[[https://github.com/jfrickmann/SoarOTX/blob/master/wiki/media/JFGRstat.png]]

Press MENU one more time to select time intervals. Use ± or Rotary to move the markers, and ENTER to change between the left and right marker. Notice that you can see the rate of change between the two markers (as units per second, e.g. m/s for altitude). This can be used e.g. to find the climb rate for an electric glider, or the sink rate to optimize camber settings.

[[https://github.com/jfrickmann/SoarOTX/blob/master/wiki/media/JFGRselect.png]]

Press EXIT (short press!) to zoom in on the selected time interval:

[[https://github.com/jfrickmann/SoarOTX/blob/master/wiki/media/JFGRrate.png]]

Press MENU again to get back to the initial view of the graph only.

Data for the current model on the same day is shown. If you want to look at yesterday's file, then you must either set back the date on your radio, or rename the file in the transmitter’s SD CARD menu. You cannot view data while logging occurs, because the log file is locked by the system.

Individual flights are identified by time gaps and by the flight mode sensor “FM” being equal to 1 for Launch mode. If there is a problem with identifying the flights correctly, then please check that the FM sensor is working correctly, and that its data is being recorded.