# Materials
You will need:
* A [Sphero](http://www.sphero.com/sphero)
![Sphero Robot](https://github.com/zenithlight/eyerobot/blob/master/Sphero.jpg)
* A [Pupil eye-tracking headset](https://pupil-labs.com/store/)
* A webcam to view the environment. We used the Logitech Webcam C210, available on [Amazon](http://www.amazon.com/Logitech-960-000617-Webcam-C210/dp/B003LVZO88) for $29.95.
* A computer with 3 USB ports and capable of running OpenCV software
* **Optional:** An assembled touch input device (This may be used to toggle the software on or off if the user cannot use keyboard-and-mouse interaction. Assembly instructions [here](https://github.com/zenithlight/eyerobot/wiki/Capacitive-sensor-assembly).

You should also have access to a room
* large enough for the sphero to roll around in
* and with a place to mount the webcam so it has a good view of the floor.

# Software installation
The following steps assume you are running Mac OS X. The steps to getting Pupil and Bluetooth set up on Windows or Linux may be different.

## Dependencies
Make sure you have [Python 2.7](https://www.python.org/download/releases/2.7/) and [Node.js](https://nodejs.org/en/) installed before continuing with setup.

## Installing Pupil software
eyerobot requires a modified version of Pupil Capture which uses a different format to send messages over the network. The code can be found at https://github.com/zenithlight/pupil. After cloning the repository, you can follow the instructions at the [Pupil wiki](https://github.com/pupil-labs/pupil/wiki/Setup#running-pupil-from-source) to build Pupil from source.

## Installing eyerobot
1. Clone the eyerobot repository.
  ```
  git clone https://github.com/zenithlight/eyerobot.git
  ```

2. Install required packages.
  ```
  cd eyerobot/
  npm install
  ```

Now all the required software is installed. Next, we will connect the hardware required to run eyerobot.

# Set up environment
1. Connect the Pupil headset. There will be two USB connectors to plug in, one for the eye camera, and one for the outward-facing camera.

2. Position the webcam so it has a clear view of the floor. Connect it to the computer via USB.

3. Pair the Sphero with the computer over Bluetooth. A step-by-step guide on how to do this can be found [here](https://github.com/zenithlight/eyerobot/wiki/Bluetooth-pairing-guide).

4. Print and affix [screen markers](https://camo.githubusercontent.com/e3029dfce1de78cccb9a1133d851e3b811e5614d/687474703a2f2f707570696c2d6c6162732e636f6d2f6d656469612f696d672f616c6c5f6d61726b6572732e706e67) to the corners of the screen for surface detection. For more information, see the [page on screen markers](https://github.com/zenithlight/eyerobot/wiki/Screen-markers).

Now everything is ready! The next step is to tell eyerobot which Sphero to connect to and the screen the user will be looking at. You can do this once, and eyerobot will remember your settings for whenever you open it.

# Configure software
1. Run the Pupil software. In the directory where you built Pupil, run
  ```    
  cd pupil_src/
  cd capture/
  python main.py
  ```
  * Two windows should appear. One will be large and have a column of buttons on the left-hand side. This is the *world camera* window. The other is small and has no buttons. This is the *eye camera* window.

2. Load required plugins.
  1. In the world camera window, locate *Load plugins* on the sidebar.
  2. Load the *Marker Detector* and *Pupil Server* plugins. These will allow Pupil to detect the screen surface and communicate with eyerobot, respectively.
    * Two more buttons should appear on the left side, *A* and *T*.

3. Add screen surface.
  1. Place the Pupil headset on your head.
  2. Look at the screen to which you affixed markers. All the markers you used should be visible in the world camera window.
  3. Click the *A* on the left side to add that as a recognized surface.
    * The edges of the screen will be highlighted on the camera view.
  4. You can rename the surface to whatever you want. This will be used as an identifier when tracking the surface in eyerobot. We used the name `screen`.

4. Launch the application. In the same directory you installed eyerobot, run
  ```
  npm start
  ```
  * A window with a pink background will appear.

5. Configure eyerobot.
  1. Click the `Configure` button on the main screen to begin.
  2. There will be a list of buttons, one for each surface detected by Pupil. Click the button that matches the surface you named in step 3.4.
  3. There will be another list of buttons, one for each paired Sphero device. Click the button for the Sphero you want to use.

That's it! Setup and configuration is all done. For steps on calibration and use, proceed to the [User's Guide](https://github.com/zenithlight/eyerobot/wiki/User's-Guide).