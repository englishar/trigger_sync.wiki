
[[/images/logo.png]] 

***
**NOTE: This wiki is still under construction**
***
# Introduction
TriggerSync is a C++ timing library for ROS that synchronises the the timestamps of multiple triggered sensors with respect to a common local clock. 

Providing sensor measurements with accurate and meaningful timestamps is important for many sensor fusion, state estimation and control applications. Accurately synchronising sensor timestamps using standard computing hardware and non-real-time operating systems is difficult due to inaccurate and temperature sensitive clocks, variable communication delays and operating system scheduling delays. 

## Dependencies
### ROS 

TriggerSync has been written as a ROS library. Has been tested on ROS Hydro and Indego. Has been written as a library for ROS using catkin. 


For each node you wish to add:

1. List TriggerSync as a dependency. Exit the find_package CMakeLists.txt in your package directory. For example this line might now read something like:
   ```cmake
   find_package(catkin REQUIRED COMPONENTS roscpp trigger_sync)
   ```
   though you are likely to also have other dependencies.
 
2. List the dependency in the package manifest (package.xml), using the build-depend and run-depend elements:
   ```xml
   <build_depend> roscpp trigger_sync </build_depend>
   <run_depend>   roscpp trigger_sync </run_depend>`
   ```


In the source code for your triggered sensor, include the TriggerSync library:
   ```c++
   #include <trigger_sync/trigger_sync.h>
   ```

Create a a new TriggerSync object by calling the constructor. 

If you have a reasonable simple system with only one trigger line and one local clock (usually the case) then you can simply call the constructor with a single argument - a string identifying the triggered sensor.

   ```c++
   TimeSync ts("my_sensor_name");
   ```

Other constructors exist that allow systems multiple trigger lines, and multiple local clocks. 

Each time a new sensor measurement is received from your sensor, simply call the `update` method, passing in both the time the measurement was taken according the the sensors internal clock, as well as the time the message was received.

   ```c++
   
   ts.update(device_trigger_time, local_recieve_time); 
   ```
   Both `device_time` and `local_time` are ros::Time 

Calling the constructor will 
Spin a new thread that will 
listen for trigger events from other sensors on the '/event' ROS topic. 
match incoming events with events added 
 

This 
this string needs to be unique (cannot be the same as other )

For further information on how to use TriggerSync see the documentation included with the source code.

### TICSync
TriggerSync requires the TICSync timing library from Oxford Mobile Robotics Group. You must have TICSync installed on your system and available on the system path to use TriggerSync.  

The TICSync library was publicly released for academic use with some geographic restrictions.  A download of TICSync can be requested from [http://mrg.robots.ox.ac.uk/ticsync/](http://mrg.robots.ox.ac.uk/ticsync/). Once TICSync is downloaded, follow the instructions to install TICSync on your system and add it to your path. 

This dependency exists because TriggerSync makes extensive use of TICSync's one-way clock estimator (an efficient implementation of the one way estimator by Moon et al. 1999) from the TICSync timing library. 
We are currently investigating including our own implementation of a one-way clock estimator so that TICSync is no longer required. 

# Authours
* Andrew English ([email](a.english@qut.edu.au))
* Patrick Ross ([email](p6.ross@qut.edu.au))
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