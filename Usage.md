# Usage

## Installation

Installing Fisheye is as simple as cloning the repository onto your device of choice. Make sure your device is running a linux distro. A lightweight distro is highly preferred.

Fisheye has two main dependencies: openCV and networktables.

To install openCV, follow [these](https://docs.opencv.org/4.x/d7/d9f/tutorial_linux_install.html) instructions, building with opencv_contrib. When you run the cmake configure command, make sure that "v4l/v4l2" has "YES" next to it. 

To install networktables, follow [these](https://github.com/wpilibsuite/allwpilib/blob/main/README-CMAKE.md) instructions and disable every build option except `WITH_NTCORE`

## Camera Names

Make sure that the cameras you have (I recommend [these](https://www.amazon.com/Arducam-Distortion-Microphones-Computer-Raspberry/dp/B096M5DKY6)) have been configured to have different names (if using an arducam, use [this](https://docs.arducam.com/UVC-Camera/Serial-Number-Tool-Guide/) to configure that). 

Plug your cameras into your device. On your device, navigate to `/dev/v4l/by-id/`. In that directory, you should see the cameras' names you set (they will have serial numbers and other stuff too). If there are two for each camera, pick the one with `video-index0` at the end.

For each camera, take the full name you found in `/dev/v4l/by-id/` and put it in the "id" section of `cameras.json`, which is found in `Fisheye/config`. Make sure you also include `/dev/v4l/by-id/`. (ex: `"id" : "/dev/v4l/by-id/usb-Arducam_Technology_Co.__Ltd._Camera_1_UC762-video-index0"`)

Additionally, at the bottom of `cameras.json`, change "frameWidth" and "frameHeight" to match your preferred frame width and height. 

## Camera Calibration

Camera calibration is done to get rid of natural distortion in a camera. To do this, we take pictures of a checkerboard with a known size. 

The more pictures you can get, the better, and a video is just a whole bunch of pictures. So, we take a video (with the camera we are calibrating) of the checkerboard in different positions and angles. The following are some tips from photonvision on calibrating your camera:

1. Ensure your images you take have the target in different positions and angles, with as big of a difference between angles as possible. It is important to make sure the target overlay still lines up with the board while doing this. Tilt no more than 45 degrees.
2. Use as big of a calibration target as your printer can print.
3. Ensure that your printed pattern has enough white border around it.
4. Ensure your camera stays in one position during the duration of the calibration.
5. Make sure you get all images from varying distances and angles.
6. Take at least one image that covers the total image area, and generally ensure that you get even coverage of the lens with your image set.
7. Have good lighting, having a diffusely lit target would be best (light specifically shining on the target without shadows).
8. Ensure the calibration target is completely flat and does not bend or fold in any way. It should be mounted/taped down to something flat and then used for calibration, do not just hold it up.
   - Note: whatever you mount the checkerboard to, make sure it is flat and small enough you can wave it around
9. Avoid having targets that are parallel to the lens of the camera / straight on towards the camera as much as possible. You want angles and variations within your calibration images.

Use [this](https://github.com/koibots8230/CameraCalibrator) to calibrate your cameras. Use recording.py to record, and calibrator.py to calibrate using that recording. Follow instructions found in comments in both recording.py and calibrator.py.

Make sure cameras are in focus before recording, and focus does not change afterwords. If focus changes after calibration, re-calibrate. 

When you have the calibration, make sure you know which camera it belongs to, and place the calibration data into cameras.json. 

## Detector Configuration

In `Fisheye/config/`, open `detector.json`. Within this file there are a few options. "tagSizeMeters" is the side length of the tag, in meters. Information on the other configuration options can be found [here](https://docs.opencv.org/4.x/d5/dae/tutorial_aruco_detection.html) at the bottom, in the section labeled "Detector Parameters".

## Networktables

If your team number is NOT 8230, change it in `networkTables.json`.

## Building & Running

Create a folder in `Fisheye/` called "build" and cd into it. Run the command `cmake ../src`. Once that is done, run `make`. To run Fisheye, simply run the command `./fisheye`. Make it run on startup using chrony.