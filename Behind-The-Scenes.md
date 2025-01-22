# Behind The Scenes

## Introduction

This section is indented for if you are interested in how Fisheye actually works. Usage 
instructions can be found on the home page.

This will not go over every single line of code in the program. Instead, it will discuss 
the concepts that the code is based upon. If you want specific implementation details, see 
the source code.

## Setup

A large chunk of the program is entirely just setup, shown in the `setupCameraValues`, 
`setupDetectorParameters` and `setupNetworktables` functions. 

Most of it is pulling the information needed out of the `.json` files for use. In the case 
of NetworkTables, it also sets up the  publishers. If you're interested in how 
NetworkTables works, see the [WPILib Docs](https://docs.wpilib.org/en/stable/docs/software/networktables/networktables-intro.html) 
on the topic. 

## Detecting the Tags

In order to get our pose from an apriltag, we first need to find the apriltag in an image. 
This is done using openCV's aruco module, using the aruco3 algorithm. I will go over the
basics of how it works, but I am just interpreting [this](https://www.researchgate.net/publication/325787310_Speeded_Up_Detection_of_Squared_Fiducial_Markers)
research paper, which the algorithm is based upon. See that if you want more details.

### Image Resizing

First, it reduces the size of the image by a factor of τ<sub>i</sub>, which, as we will
see later, is dynamically adjusted. 

### Thresholding

The big reason for reducing the image size is for thresholding. Thresholding is one of
the most computationally expensive operations performed in order to find the apriltag,
and its processing time is proportional to image size. 

Thresholding is a type of [image segmentation](https://en.wikipedia.org/wiki/Image_segmentation)
where you convert all pictures in an image into either black or white pixels. Since the 
apriltags themselves are black and white, this works to make the whole process simpler.

The algorithm uses a method of thresholding called global thresholding, which uses a 
single value to determine what makes something black vs white. What makes it special
is that if no tags were detected in the last frame, it runs through the entire process 
(including steps after this) three times with three randomly selected threshold values. If 
no tag is found after these three, it is assumed there is no tag visible. If a tag or tags 
are found, it performs a histogram on their pixel values, then uses [Otsu's algorithm](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=4310076)
to find the optimal threshold value for the next frame. 

The reason that it performs the test three times is so that it is able to adapt to
lighting changes, both smooth and abrupt. Additionally, the algorithm uses global 
thresholding instead of [adaptive thresholding](https://encord.com/blog/image-thresholding-image-processing/)
as adaptive thresholding is rather expensive, and its method achieves a similar result.

### Contour Extraction & Filtering

Once it has the thresholded image, the algorithm then needs to find contours, or outlines.
It uses the [Suzuki and Abe algorithm](https://www.academia.edu/15495158/Topological_Structural_Analysis_of_Digitized_Binary_Images_by_Border_Following)
in order to find all the contours in the image. 

The thing is, we don't want all the contours, we just want the contours that are square.
Thing with that is that due to perspective, the apriltags' contours are not going to be
square. So, the algorithm does two things. Firstly, it throws out all the small contours
based on their perimeter size. Then, it uses the [Douglas and Peucker algorithm](https://www.ceid.upatras.gr/webpages/faculty/papaioan/2023-tlmtcs/Douglas73.pdf)
to approximate polygons, and rejects ones that do not approximate 4 corner convex polygons.


### Creation of an Image Pyramid

The next step is to create something called an image pyramid. Essentially, an image pyramid is where you take a starting image, then create versions of it at smaller and smaller resolutions. In this case, it goes until the smallest image is as close to the minimum marker size specified in the config.

### Code(id) Extraction

The algorithm them uses that image pyramid to get the apriltag at an approximately constant resolution, guaranteeing that the zoomed-in image of the apriltag (called the canonical image) is obtained, and the id is extracted in almost constant time with the minimum computation possible. It then uses [Otsu's algorithm](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=4310076)
to decode the apriltag into an array of bits (since that is ultimately what an apriltag is, just visually expressed), which can then be used to 
both determine if the thing is actually an apriltag, as well as determine its id if it is one.

### Corner Upsampling

Remember that all of this has been conducted in a scaled-down image. The thing is, for 
maximum accuracy, the corners need to be in reference to the maximum resolution image.

So, the algorithm needs to take the corners its found, and scale them up. The issue is,
since the resolution difference can be drastic, directly converting can lead to errors.
So, it does it in incremental steps, going larger and larger until it reaches the final
resolution. For each step, it first directly upscales the corner positions, then performs
a refinement process to hone it in.

### Estimation of Perfect Image Scaling

In order to optimize the scale the image is set to, the algorithm does the following:
1. When no tag is detected in the last frame, no downscaling is performed
2. When a tag is detected in the last frame, it adjusts the scalar proportional to the
size of the tag in the frame

### Bringing it back together

All of this is done in a single line (`detector.detectMarkers(...);`). That returns a 
list of all detected apriltag corners and ids.

## Computing Pose

Once we have the corners of our apriltags, we can then solve for its pose relative to the 
camera. This is done using OpenCV's `solvepnp`, specifically using the IPPE_SQUARE method.

I haven't taken the time to get to understand the underlying math behind this, but if you
are interested, here is [the paper](https://encov.ip.uca.fr/publications/pubfiles/2014_Collins_etal_IJCV_plane.pdf)
that opencv based the IPPE_SQUARE method on.

I can however explain the usage of `solvepnp`. `solvepnp` takes 8 arguments:
1. Object Points
2. Image Points
3. Camera Matrix
4. Distortion Coefficients
5. Output Rotation Vector
6. Output Translation Vector
7. Use Extrinsic guess
8. Method

In our use case, the object points correspond to a set of coordinates, in meters, that
have each corner of the tag, with (0, 0, 0) being at the center of the tag. 

The image points are simply the corners of the apriltag that we found in the previous step.

Skipping over the camera matrix and distortion coefficients, as we will go over them in
their owns section, the output vectors are exactly what they say they are, just vectors
that store the outputs.

Use extrinsic guess is a parameter only used for the ITERATIVE method of `solvepnp`.

The method denotes which algorithm `solvepnp` will use. In our case, the best option
is IPPE_SQUARE, specifically meant for usage with flat squares.

### Calibration

The camera matrix and distortion coefficients are both part of the camera calibration. 
No matter what you do, you will have some form of distortion in your image. This distortion 
comes in two major forms: radial and tangential. 

Radial distortion is when straight lines appear curved, like shown below:

![radialDistortion](https://clickitupanotch.com/wp-content/uploads/2014/06/lens-distortion-graphic.jpg)

Tangential distortion occurs when the camera is not perfectly aligned to the plane you are
imaging, causing near things to look bigger and far things to look smaller.

To get rid of this, we can calibrate our camera, gathering enough data in order to estimate
the camera matrix and distortion coefficients, which together, can reduce distortion 
significantly.

### Inverse

You may have noticed earlier that I said solvepnp gives the tag's position relative to the
camera. Thing is, we need the camera's position relative to the tag, as the tag is the
thing in a constant position, and the camera the thing moving. So, we first convert the
rotation vector into a rotation matrix using the `Rodrigues` method, then use that to
create a homogenous transformation matrix, like shown here:

![transformMatrix](https://www.brainvoyager.com/bv/doc/UsersGuide/CoordsAndTransforms/Images/TransformationMatrix1.png)

The left 3x3 is the rotation matrix, and the right 1x3 is the translation vector. Then,
we simply find the inverse of the matrix, giving us the pose of the camera relative to
the tag. 

## Multithreading

### Why multithread?

The final major part of Fisheye is multithreading. When you run code normally, that code 
runs on one singular thread, just following your instructions sequentially. But, by
multithreading, you can have multiple pieces of code doing things at the same time, vastly
improving performance, provided your CPU has enough threads to keep up.

### Thread Pools - What They Are & Why We Use Them

Thread pools are an architecture used in multithreading. Thread pools work by keeping a
set number of threads active, and having a queue that can receive tasks, which it then
distributes to the threads. An example is shown below:

![threadPool](https://jenkov.com/images/java-concurrency/thread-pools-1.png)

There are a couple of reasons for using a thread pool. The first is that, since it keeps
its threads running, they never get created or destroyed, both of which take a 
significant amount of time for the computer to do. The other reason, and the reason that 
we don't simply make the threads then just have them loop, is it lets us dynamically 
adjust how each thread gets used.

### Dynamic Thread Allocation - Why & How

The reason why being able to dynamically adjust what each thread is doing is so 
important is that it allows us to focus most of our threads on cameras that actually
see apriltags. That allows us to get as much data as possible, giving the overall pose 
estimator more data points, improving accuracy. 

The way the dynamic thread allocation works is pretty simple. Each camera has a variable
called `tagSightings`. That variable gets increased by one every time a thread detects an
apriltag, and reduced by one each time a thread does not see a tag. The variable has a 
user-specifiable upper limit, and a lower limit of 0. Once that variable is over a 
user-specifiable threshold, that all other cameras get a user-specifiable reduced number
of threads, and that camera gets the rest. If another camera starts detecting a tag as
well, they share evenly. Once no cameras see any tags anymore, all cameras return to 
their user-specifiable default number of threads. 

### On The RIO

The information passed to the roboRIO is the camera pose relative to the tag. The RIO then
performs two operations:
1. Turning the pose of camera relative to the tag into the camera's absolute position on the field
using the known pose of the apriltag
2. Turning that camera absolute pose into the robot's absolute pose using the cameras position relative to the
center, combined with the gyro's reading of rotation (which is more accurate than the rotation obtained from 
apriltags). 

That final pose, combined with the timestamp taken when the image was read, is passed into
the `SwerveDrivePoseEstimator` object, where it combines with odometry.