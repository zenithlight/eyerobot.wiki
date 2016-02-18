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

# Software setup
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

3. Pair the Sphero with the computer over Bluetooth.

Now everything is connected! To run the application, run `npm start` in the same directory you installed eyerobot.

For steps on calibration and use, proceed to the [User's Guide](https://github.com/zenithlight/eyerobot/wiki/User's-Guide).