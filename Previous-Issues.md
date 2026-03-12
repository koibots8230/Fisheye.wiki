# Previous Issues

|Issue|Cause|Solution|
|---|---|---|
|Odometry no longer updating after a redeploy|The program remembers old timestamps, and thinks any new data is "old" and just ignores it|Setting the topic's `persistent` and `cached` to false|
|Pose is inaccurate in a inconsistent manner|Calibration is likely incorrect|Make sure your calibration is up-to-date, on the right camera, and make sure you calibrate at the same resolution that you run fisheye. *Note*: If you're using an opencv program to calibrate your camera, make sure you explicitly set the resolution, it does not always default to your cameras max resolution.|
|Pose is inaccurate by a consistent few inches (per camera)|Likely your camera positions being incorrect|Make sure you have accurate positions and rotations for your cameras|
|Pose switches back and forth rapidly|Two cameras giving different poses, two tags giving different poses|Check camera pose & calibration, check stored tag poses|
|Pose <u>occasionally</u> "jumps" briefly to a relatively nearby position|Could be casued by [pose ambiguity](https://www.researchgate.net/figure/llustration-of-pose-ambiguity-It-is-a-geometric-illusion-There-seems-to-be-more-than_fig1_261125346)|Often will get thrown out or absorbed by the filter, but if its happening consistently, make sure your camera isn't looking directly at apriltags, instead at an angle. Also try tightening your filtering|