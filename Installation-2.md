All FrSky Taranis models, and Jumper T12 transmitters are currently supported. Unfortunately, FrSky Horus models and Jumper T16 cannot currently be supported. Your transmitter must run OpenTX version 2.3.x to use the SoarOTX programs. 

### If you are running OpenTX 2.2.x
***
**Download OpenTX Companion 2.3.x [here](https://www.open-tx.org/downloads).**
***
After installing Companion on your computer, create a radio profile matching your radio, click Download and Check for Updates. Download the firmware and the SD card files. To connect your radio to the computer, press the rudder and aileron trim buttons together towards the middle, and turn on the radio. Then connect it with a mini-USB B cable. First click Backup Radio to File, and also make a backup copy of your SD card. Then click Write Firmware to Radio and select the newly downloaded firmware. Finally, unzip the SD card files, format your SD card, and copy the fresh card content over.

### Install SoarOTX models and SD card files on your radio
***
**Download a ZIP archive with the SoarOTX program files and the SD card files for SoarOTX from [here](https://github.com/jfrickmann/SoarOTX/archive/master.zip).**
***
Copy the content from SD-CARD over to your transmitter's SD card. Always copy directly from the SoarOTX Zip archive; not files that may have been used by Companion on your computer. Copy the SCRIPTS and IMAGES folders on top of the existing ones, so files will merge to the right places. If you have an earlier version of SoarOTX already, then it is a good idea to delete the existing script files, to avoid conflicts. Next, copy the models over to your radio:

* Open the SoarOTX radio file. If you have an Xlite radio, open the Xlite file, otherwise open the X9D+ file and let Companion convert it to your radio.
* Read models and settings from your own radio.
* Drag the model templates over to your own radio’s file.
* Write models and settings to the radio from your own radio's file.

Now you should be ready to setup your first model from a SoarOTX template.