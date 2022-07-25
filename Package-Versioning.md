Make sure all packages within this repo have the same version number, as bloom the release tool will be unable to release the package:
 > bloom will only operate on an entire repo and everything in the repo must be in the same version. This is because the nature of tagging a repo is global across the repo so it asserts that all packages have the same version.
And bloom operates on the repo, hiding the files in the local checkout will not work.
from: [here](http://answers.ros.org/question/60138/bloom-runtimeerror-two-packages-have-different-version-numbers/).

Package versions convention:
- `0.xx.xx` for ROS melodic (gazebo9)
- `1.xx.xx` for ROS noetic (gazebo11)