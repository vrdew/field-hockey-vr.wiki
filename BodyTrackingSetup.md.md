# Body Tracking Setup

## Available Options:

There are currently two available options for the body tracking setup. 

There are three factors for selecting the right option when running the game. We will be ranking each option on these three factors (from 1 to 3) to help you choose correctly. 

Factors:
1. Hassle (lower the better)
2. Time (lower the better)
3. Accuracy (higher the better)

1. Meta Inside out full body tracking: this tracking uses upper body tracking with the quest's internal cameras and then generative legs for the lower body. 
Rating: 
Hassle: 1
Time: 1
Accuracy: 1

2.  Vive Trackers: require setting up the Vive streaming hub, SteamVR and OpenVR space calibrator. This is a wired option as you need Quest Link and need to connect The quest to your PC:.
Rating:
Hassle: 3
Time: 3
Accuracy: 3

## How to set up vive tracking?:

### Requirements:
You will need to download and install the latest version of:

1. SteamVR (so basically Steam)
2. Open VR Space Calibrator (get it from [here](https://github.com/pushrax/OpenVR-SpaceCalibrator/releases))
3. Vive Streaming Hub (download from [here](https://www.vive.com/uk/vive-hub/download) go to settings, switch on beta program and enter the code: VIVEUTRCPREVIEW) 

Steps to take:

1. Connect your Meta Quest to your PC using a long cable
2. Run Open VR space calibrator
3. Put on the headset and enable quest link by going into settings and connect to your PC which you will see there. Ensure Airlink is disabled. 
4. Connect the wireless dongle of vive to the PC using the extension cradle
5. Open Steam and search for Steam VR. Play it. Then go to Startup/Shutdown > Manage Steam VR addons > Toggle HTC business streaming to off and make sure vive ultimate is on. Also toggle on the O1 space calibrator. 
6. Once you have downloaded and installed Vive Hub, you should see the Vive Ultimate Tracker in the sidebar, click on that. 
7. Follow the instructions there and pair your trackers. Ensure that you follow the instructions there to pair them properly. If anything goes wrong, just unpair that tracker and pair again. If it shows tracking lost after everything don't worry, that will be fixed later when you can just bring the tracker in an open view and it will work fine. 
8. Set up the tracking map for the trackers (this step is complex and will take time or at least it is now, maybe in the future they will make it easier/better). Don't do the Space calibration from here. 
9. Go to about and make sure everything is updated. If you see an option to update anything do it. Also make sure that the tracker firmware and dongle firmware is updated
10. Now open Steam VR and you should be able to see the three trackers connected on the screen. Go to Devices > Manage Trackers > Find the three vive trackers and give one of them to right ankle, one of them to left ankle and one of them the waist. Note which one is which as you will have to attach the correct one to the correct body part.
11. Open Open VR space calibration: make sure that you can see the 3 trackers in the target device and the quest and the 2 meta quest controllers on the left hand side of the screen. Now select the right controller and the right ankle tracker (whichever the correct one is as you set it before in Steam VR). Now attach the right ankle tracker to the right ankle and click on start calibration. Make sure it is set to slow in the dashboard so as to ensure greater accuracy of calibration. Once it is complete, select the left ankle tracker to the left ankle, select the tracker and the left controller and click on start calibration again. Now for the last time the tracker at the waist with the Quest headset itself and calibrate that.
12. Once this is done you can just ensure that all of the three trackers still show ready and tracking in Vive Streaming and they aqre shown in steam VR.

Launch the game and you can now start playing. 


