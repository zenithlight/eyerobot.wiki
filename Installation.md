# Materials
You will need:
* A [Sphero](http://www.sphero.com/sphero)
* A [Pupil eye-tracking headset](https://pupil-labs.com/store/)
* A webcam to view the environment. We used the Logitech Webcam C210, available on [Amazon](http://www.amazon.com/Logitech-960-000617-Webcam-C210/dp/B003LVZO88) for $29.95.
* A computer with 3 USB ports and capable of running OpenCV software
* (Optional) An assembled capacitive touch sensor (This may be used to toggle the software on or off if the user cannot use keyboard-mouse interaction. Assembly instructions [here](https://github.com/zenithlight/eyerobot/wiki/Capacitive-sensor-assembly).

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
    git clone https://github.com/zenithlight/eyerobot.git

2. Install required packages
    cd eyerobot/
    npm install

That's it! Now all the required software is installed. Next, we will connect the hardware required to run eyerobot.

# Set up environment
1. Connect the Pupil headset. There will be two USB connectors to plug in, one for the eye camera, and one for the outward-facing camera.

2. Position the webcam so it has a clear view of the floor. Connect it to the computer via USB.

3. Pair the Sphero with the computer over Bluetooth. A step-by-step guide on how to do this can be found [here](https://github.com/zenithlight/eyerobot/wiki/Bluetooth-pairing-guide).

4. Print and affix [screen markers](https://camo.githubusercontent.com/e3029dfce1de78cccb9a1133d851e3b811e5614d/687474703a2f2f707570696c2d6c6162732e636f6d2f6d656469612f696d672f616c6c5f6d61726b6572732e706e67) to the corners of the screen for surface detection. For more information, see the [page on screen markers](https://github.com/zenithlight/eyerobot/wiki/Screen-markers).

Now everything is ready! The next step is to tell eyerobot which Sphero to connect to and the screen the user will be looking at. You can do this once, and eyerobot will remember your settings for whenever you open it.

# Configure software

1. Launch the application. In the same directory you installed eyerobot, run
    npm start

  * Three windows will appear. Two will display the images from the Pupil headset camera, and one will be a screen with a pink background.

2. Load required plugins

  1. In the world camera window (large window with buttons *C* and *R* on the left side), locate *Load plugins* on the sidebar.

  2. Load the *Marker Detector* and *Pupil Server* plugins.

    * Two more buttons should appear on the left side, *A* and *T*.

3. Add screen surface

  1. Place the Pupil headset on your head.

  2. Look at the screen which you affixed markers to. All the markers you used should be visible in the world camera window.

  3. Click the *A* on the left side to add that as a recognized surface.

    * The edges of the screen should be highlighted on the camera view.

  4. Set the name of the surface to `screen`. This is so the eyerobot software knows which surface to use for eye-tracking.

For steps on calibration and use, proceed to the [User's Guide](https://github.com/zenithlight/eyerobot/wiki/User's-Guide).