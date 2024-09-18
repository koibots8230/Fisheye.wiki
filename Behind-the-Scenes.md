# Behind the Scenes

## The Problem

The problem that Fisheye solves overall is pose estimation, using apriltags. We can further break that down into a few parts:
1. Detect the apriltag in an image
2. Estimate the camera's pose relative to the apriltag
3. Use the tag's known pose to find an absolute position of the camera
4. Translate the camera pose to a robot pose

We want to accomplish these steps as fast as possible, as the less time it takes, the more time we have to get more data.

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
- Distortion Coefficents
- Output rotation vector
- Output translation vector
- Boolean parameter (not applicable for us)
- Method

The object points relate the pixel values of the corners to real measurements. These are what solvepnp bases it's output on. In our case, the object points are just coordinate values of 4 corners of an apriltag-sized square. 

### Camera Calibration

In order to explain what the camera matrix and distortion coefficients are, we first have to understand why they are there. Every camera lens on this planet has some distortion. There are two main forms of distortion: radial and tangential. Radial distortion is caused by an unequal bending of light, causing the outer edge to either appear stretched or squished. Tangential distortion is caused by the lens and image plane not being in perfect parallel. You can see an example of both below:

![distortion](https://media.geeksforgeeks.org/wp-content/uploads/20230428155936/Distortion.webp)

While those examples are pretty extreme, even a small amount of distortion can seriously mess up your pose estimation, as apriltag corners will be in the wrong places. So, we've got to get rid of the distortion. That's where the camera matrix and distortion coefficients come in.

The camera matrix and distortion coefficents can be used to model the distortion of a specific camera at a specific focal length, which can then be used to undo the distortion. 

Getting the camera matrix and distortion coefficents is covered in the usage section.

### Back to Solvepnp

Going back to solvepnp, the remaining 