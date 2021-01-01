In order to use this program, you need a few things:
* **Computer**
* **Vehicle that you are able to tune (along with a few settings in that tune, more on that later)**
* **Wideband O2 gauge and some way of logging MAP, RPM, and TPS (if necessary). Ideally, you would log these using the same device. **

Personally, I am tuning an LS swapped 91 Caprice, and as such, this program displays an inherent bias for LS-platform vehicles. However, it should be very easy to modify for your use case, and you may not even have to change anything. My workflow is as follows - PCM Hammer to read my PCM, and an Innovate LM2 to log the parameters I need. I would highly suggest the LM2 to simplify logging, as it uses the OBDII port of the vehicle to log the necessary parameters alongside AFR. Otherwise, you would have to somehow merge two logs together, which would be both a pain and inaccurate.

You need to make sure that your vehicle is not influenced by any other factors, like the MAF or entering closed loop. An excellent guide for how to do this can be found here: https://www.hptuners.com/help/vcm_editor_tuning_how_to_user_sd.htm

Of course, this is written for an HPTuners setup, but regardless of platform, any tuning software should be able to handle editing the tables mentioned here. I had no problem doing it with TunerPro.

Once you have your logs, they need to be in the following format, with no header or title for a field. 

**RPM MAP AFR**

or (if PE mode enabled)


**RPM MAP AFR TPS**

The values may be separated by any non-numerical value, so a space, tab, or comma would be fine. Two example logs are provided, "petest.csv" and "test.csv". You can probably guess the difference between the two logs, with one being for PE mode and the other for normal tuning. 

Once you have a log file, place it in the same place as VE.exe. Open VE.exe, and follow the prompts, which are for the most part fairly self explanatory. Your tuned VE table will be output to a file, VE_Tuned.txt, that should be able to be pasted directly into your tuning software. 

If this doesn't work (probably because you're using TunerPro, which is iffy when copy pasting large amounts of data), instead paste into an Excel spreadsheet or Google sheet, which seems to apply some magic rendering able to be copied once again and pasted into your tuning software. This process is illustrated below.

![](https://github.com/hkaase/SpeedDensityTuner/blob/main/Documentation/step1.PNG)
The contents of the VE_corrected.txt are copied to the clipboard.
![](https://github.com/hkaase/SpeedDensityTuner/blob/main/Documentation/step2.PNG)
The contents are pasted into an Excel spreadsheet. These cells are then copied to the clipboard.
![](https://github.com/hkaase/SpeedDensityTuner/blob/main/Documentation/step3.PNG)
The contents are pasted back, and it magically works.