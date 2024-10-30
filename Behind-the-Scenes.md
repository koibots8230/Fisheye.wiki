# Behind the Scenes

## The Problem

The problem that Fisheye solves overall is pose estimation, using apriltags. We can further break that down into a few parts:
1. Capture an image
2. Detect the apriltag in the image
3. Estimate the camera's pose relative to the apriltag
4. Use the tag's known pose to find an absolute position of the camera
5. Translate the camera pose to a robot pose

We want to accomplish these steps as fast as possible, as the less time it takes, the more time we have to get more data.

## Capturing the Image

Capturing an image is fairly simple. Each camera gets its own thread so that they can operate independently of one another. We then use opencv's `VideoCapture` in order to interact with the cameras and get the images.

## Detecting the Tag

Detecting an apriltag is the most computationally expensive part of the operation, as it has to perform multiple steps on an image, which is essentially just a massive array of data. This means that it's important to detect the apriltag as efficiently as possible. 

That's what aruco does. The aruco library is a part of opencv, and handles the detection of the apriltag. It uses a [much faster](http://andrewd.ces.clemson.edu/courses/cpsc482/papers/RMM18_speededAruco.pdf) method of detecting apriltags, which reduces the total time to get a pose significantly. 

In code, using aruco is quite simple. We create a dictionary, which tells it the configuration of each apriltag, and combine it with a parameters object, which just stores the configuration options. 

Then, it's as simple as:
```C++
detector.detectMarkers(frame, corners, ids, rejectedCorners);
```

That gives us the corners of any apriltag(s) in the image, as well as the id(s). 

## Estimating Pose

Estimating pose is the next step, and the last that gets performed on the coprocessor. In order to get the pose, we use opencv's solvepnp. Solvepnp takes quite a few parameters:
- Object points
- Apriltag corners
- Camera Matrix
- Distortion Coefficients
- Output rotation vector
- Output translation vector
- Boolean parameter (not applicable for us)
- Method

The object points relate the pixel values of the corners to real measurements. These are what solvepnp bases it's output on. In our case, the object points are just coordinate values of 4 corners of an apriltag-sized square. 

### Camera Calibration

In order to explain what the camera matrix and distortion coefficients are, we first have to understand why they are there. Every camera lens on this planet has some distortion. There are two main forms of distortion: radial and tangential. Radial distortion is caused by an unequal bending of light, causing the outer edge to either appear stretched or squished. Tangential distortion is caused by the lens and image plane not being in perfect parallel. You can see an example of both below:

![distortion](https://media.geeksforgeeks.org/wp-content/uploads/20230428155936/Distortion.webp)

While those examples are pretty extreme, even a small amount of distortion can seriously mess up your pose estimation, as apriltag corners will be in the wrong places. So, we've got to get rid of the distortion. That's where the camera matrix and distortion coefficients come in.

The camera matrix and distortion coefficients can be used to model the distortion of a specific camera at a specific focal length, which can then be used to undo the distortion. 

Getting the camera matrix and distortion coefficients is covered in the usage section.

### Back to Solvepnp

Going back to solvepnp, the remaining parameters are just our outputs, and then the pose solving method, which we use ippe_square.

### Adjusting outputs

Solvepnp outputs a rotation and translation vector. But, these are where the tag is relative to the camera, not where the camera is relative to the tag (what we want). So, we turn the rotation vector into a rotation matrix, then turn them into a homogeneous transformation matrix and find the inverse, giving us the camera relative to the tag.

## NetworkTables

Once we have the adjusted outputs, we use wpilib's NetworkTables in order to send them to the RIO, along with the associated tag ID. NetworkTables works on a system of publishers and subscribers, so we simply create and then use publishers for each camera. One thing to note is that we record the timestamp we send when we first capture the image, instead of when we send it, so that the processing time does not cause inaccuracies. 

## On-RIO

When the data gets to the RIO, we match the tag's ID to a known position, then offset it by the translation and rotation vectors. We offset it further to account for the camera's position on the robot, then we have our final pose! That, along with the timestamp, gets sent to the `SwerveDrivePoseEstimator` object, which uses a kalman filter in order to meld the vision positions with odometry data (tracking the wheels), giving us the best of both worlds.

## A Couple of Notes

- Most of the code is just setup. The actual part that does pose estimation is up at the top
- Apriltag poses can oftentimes be somewhat inaccurate. It gets worse the further away you are from a tag (less pixels = less precision)
- You can occasionally run into an issue with apriltags known as ambiguity. Essentially, from certain angles, the perspective of the tag means it could actually be in two different positions, and the computer doesn't always pick right. Here's an example: 

![ambiguity](https://docs.wpilib.org/en/stable/_images/planar_ambiguity1.png)

  - There is no concrete way to deal with ambiguity, its a issue inherit to the problem. Adding checks for things like movement that would not be possible (ex: going from 0,0 to 10,10 in a second), being in the air, etc can help.