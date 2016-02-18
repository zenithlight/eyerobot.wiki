Now that you have all the software set up and the hardware running, it's time to get started.

# Launching the software
You will need two terminal windows, one for Pupil, and one for eyerobot.

In the Pupil terminal window, run:

```
cd pupil/pupil_src/capture
python main.py
```

In the eyerobot terminal window, run:

```
cd eyerobot
npm start
```

# Calibrating Pupil
Whenever you use the app, you should calibrate Pupil first. This ensures that the gaze control will be accurate and reliable.

1. Put the Pupil headset on your head.

2. Adjust the eye camera so it has a clear view of your eye.

  * It can be helpful to look at the eye camera window while you are doing this, to ensure the angle is good and your eye is not obscured by eyelashes or other objects.

3. Begin screen calibration.

  1. Press the C at the left side of the world camera window.

  2. Look at each target as it appears. There are nine targets in total.

# Use eyerobot
Provided you have configured eyerobot as described in [Installation](https://github.com/zenithlight/eyerobot/wiki/Installation#configure-software), all you have to do is click `Start` on the eyerobot main menu and it will take care of everything for you! The webcam image will be displayed on-screen. To control the Sphero, simply look at where you want it to go!

You can verify that everything is working correctly if the Sphero glows blue. If something went wrong here, check [Troubleshooting](https://github.com/zenithlight/eyerobot/wiki/Troubleshooting) for help.