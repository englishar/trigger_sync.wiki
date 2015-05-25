
[[/images/logo.png]] 

***
**NOTE: This wiki is still under construction**
***
# Introduction
TriggerSync is a C++ timing library for ROS that synchronises the the timestamps of multiple triggered sensors with respect to a common local clock. 

Providing sensor measurements with accurate and meaningful timestamps is important for many sensor fusion, state estimation and control applications. Accurately synchronising sensor timestamps using standard computing hardware and non-real-time operating systems is difficult due to inaccurate and temperature sensitive clocks, variable communication delays and operating system scheduling delays. 

## Dependencies
### ROS 

TriggerSync has been written as a ROS library. 

For each node you wish to add:

...asdf
1. List TriggerSync as a dependency. Exit the find_package CMakeLists.txt in your package directory. For example this line might now read something like:

⋅⋅⋅find_package(catkin REQUIRED COMPONENTS package-names)

Add TriggerSync as a dependency to your project's CMakeLists.txt file in your package directory. 
find_package(catkin REQUIRED COMPONENTS roscpp)

catkin:
As is usual with using any ROS library in your , edit your CMakeLists.txt to include trigger_sync. For example your CMakeLists.txt file might look like this:



file might look something like this:
CATKIN_DEPENDS roscpp sensor_msgs geometry_msgs tf trigger_sync


Add as a build dependency for package.xml file:

<build_depend>time_sync</build_depend>

find_package(catkin REQUIRED time_sync )

Add to the list of catkin required components 
find_package(catkin REQUIRED COMPONENTS ${PTGREY_DEPS})


find_package(catkin REQUIRED tf time_sync )

catkin_package(
#  INCLUDE_DIRS include
#  LIBRARIES vectornav
   CATKIN_DEPENDS roscpp sensor_msgs geometry_msgs tf time_sync
#  DEPENDS system_lib
)


Has been written as a library for ROS using catkin. 

Has been tested on ROS Hydro and Indego


### TICSync
The clock estimator in the TriggerSync library is is an efficient implementation of the one way estimator by Moon et al. 1999  from the TICSync timing library. The TICSync library was publicly released for academic use with some geographic restrictions. A download of TICSync can be requested from [http://mrg.robots.ox.ac.uk/ticsync/](http://mrg.robots.ox.ac.uk/ticsync/)


TICSYNC is currently not included  can be downloaded from here.

we are currently investigating the including our own implementation of of a clock estimator 

Oxford's TICSYNC.  Not that this library is 

# Authours
* Andrew English ([email](a.english@qut.edu.au))
* Patrick Ross
* David Ball
* Ben Upcroft
* Peter Corke

# References

The time synchronisation approach used in TriggerSync is based on the following paper. Please cite this paper when using this toolbox or parts of it in an academic publication.

* Andrew English, Patrick Ross, David Ball, Ben Upcroft, Peter Corke (2015). TriggerSync: A Time Synchronisation Tool.  In Proceedings of the IEEE International Conference on Robotics and Automation (ICRA), Seattle, USA.

# Licence(BSD)
Copyright (c) 2015, Andrew English, Queensland University of Technology, Brisbane, Australia
All rights reserved.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.