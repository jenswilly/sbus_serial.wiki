# SBUS parsing node for ROS2

This project is a [ROS](https://ros.org) node for parsing _SBUS_ serial data for remote control (teleoperation) of ROS-based robots. SBUS is a serial protocol for RC receivers where the values of up to 16 channels are sent over one serial channel.

The format of the data is not quite standard serial data so a bit of unpacking and conversion is required. This node will read input from an SBUS receiver on the UART input and parse the channel values.

The raw channel values can also be mapped to a specified range (e.g. 0-255 or -100 to +100) if that is more convenient.

### License

This source code in this project is licensed under the **MIT License**.

## Credit…

… where credit is due. Most information and the important parts of the code is from the [RPG Quadrotor Control project](https://github.com/uzh-rpg/rpg_quadrotor_control) by the [Robotics and Perception Group](https://www.ifi.uzh.ch/en/rpg.html) at the University of Zurich. Many thanks to everyone involved in that project. 🙇‍♂️

Read their [Wiki](https://github.com/uzh-rpg/rpg_quadrotor_control/wiki) – it contains lots of information about the details of the SBUS protocol and more.

## Versions

This project is tested on the following setup:

* **OS:** Ubuntu 22.04.4
* **ROS:** Humble Hawksbill

## Hardware and wiring

There is separate [page about the required hardware setup](Hardware).

## ROS
The `sbus_serial` package contains two nodes: `sbus_serial_node` and `sbus_cmd_vel_node`. The first simply publishes SBUS data while the second subscribes to `/sbus` messages and publishes `Twist` messages on the `/output/sbus/cmd_vel` topic.

The `sbus_cmd_vel_node` is intended as a simple example of how to use SBUS messages for teleoperation.

You can launch the nodes manually using `rosrun` or (recommended) using `roslaunch sbus_serial sbus_serial.launch` or `roslaunch sbus_serial sbus_cmd_vel.launch`.

### Installation
Clone the git repo (be sure to use the `ros2` branch) in your workspace source folder (e.g. `ros2_ws/src`) and run `colcon build` in the workspace directory.

```
#!bash
$ cd ros2_ws/src
$ git clone git@bitbucket.org:jwrobotics/sbus_serial.git -b ros2
$ colcon build
```

If no errors are reported, all is well.

### Topics
The `sbus_serial_node` publishes on the `/sbus` topic. Publishing rate defaults to 5 Hz and can be configured with the `refresh_rate_hz` parameter (see section on Parameters).

### Messages
The `/sbus` topic contains messages of type `Sbus` with the following structure:

```
#!msg
Header header
int16[16] rawChannels
int16[16] mappedChannels
bool failsafe
bool frame_lost
```

#### Fields
* `header`: standard ROS message header. `frame_id` is not used.
* `rawChannels`: array of 16 channels raw values. The raw values are the 11 bit values sent on the SBUS. (See the section on Calibration to find your TX/RX min and max values.)
* `mappedChannels': array of 16 channels where the raw values have been mapped to a user-defined range using the `outMinValue` and `outMaxValue` parameters.
* `failsafe`: Boolean containing the failsafe flag from SBUS. If this is `true` it usually means that the transmitter has been switched off (or moved out of range).
* `frame_lost`: Boolean containing the frame-lost flag from SBUS. Dropped frames indicate poor radio connection.

#### Mapping values and Calibrating
Instead of relying on the raw values (which on my receiver and transmitter range from 172 to 1811), the values can be mapped onto a user-specified range – for example, 0-255 or -100 to +100.

The mapped range must be 16 bit integers, so from `-32768` to `32767`.

Specify the start of the desired range in the `outMinValue` parameter and the end of the range in the `outMaxValue`. (Values are clamped to the specified range so they will never exceed it.)

In order for mapping to work correctly, the `rxMinValue` and `rxMaxValue` parameters must be set to the minimum and maximum values from the receiver, respectively. These values depend on the exact configuration of endpoints etc. in the transmitter.

To check the raw values coming from the transmitter/receiver, run the application `sbus_calibrate` passing the serial port to use as an argument (the application is built with the normal `colcon build` and placed in `install/sbus_serial/share`):

```bash
$ cd ros2_ws
$ install/sbus_serial/share/sbus_serial/sbus_calibrate /dev/ttyTHS2
```

This will start reporting the raw values (and failsafe and frame lost flags) from the receiver. Move the sticks/levers/dials to find minimum and maximum values.

```
Ch1: 0992, Ch2: 0992, Ch3: 0173, Ch4: 0995, Ch5: 0172, Ch6: 1811, Ch7: 0992, Ch8: 0992, Ch9: 1811, Ch10: 0992, Ch11: 0000, Ch12: 0000, Ch13: 0000, Ch14: 0000, Ch15: 0000, Ch16: 0000, FS: 0, FL: 0
Ch1: 0992, Ch2: 0992, Ch3: 0172, Ch4: 0995, Ch5: 0172, Ch6: 1811, Ch7: 0992, Ch8: 0992, Ch9: 1811, Ch10: 0992, Ch11: 0000, Ch12: 0000, Ch13: 0000, Ch14: 0000, Ch15: 0000, Ch16: 0000, FS: 0, FL: 0
Ch1: 0992, Ch2: 0992, Ch3: 0173, Ch4: 0995, Ch5: 0172, Ch6: 1811, Ch7: 0992, Ch8: 0992, Ch9: 1811, Ch10: 0992, Ch11: 0000, Ch12: 0000, Ch13: 0000, Ch14: 0000, Ch15: 0000, Ch16: 0000, FS: 0, FL: 0
Ch1: 0992, Ch2: 0992, Ch3: 0173, Ch4: 0995, Ch5: 0172, Ch6: 1811, Ch7: 0992, Ch8: 0992, Ch9: 1811, Ch10: 0992, Ch11: 0000, Ch12: 0000, Ch13: 0000, Ch14: 0000, Ch15: 0000, Ch16: 0000, FS: 0, FL: 0
^C
```

### Testing
To verify the package is working, first make sure you have connected the receiver correctly (see [hardware setup](Hardware.md)) then run the following:

```
#!bash
$ roslaunch sbus_serial sbus_serial.launch
```
This should start without any errors. Now run:
```
#!bash
$ rostopic echo /sbus
```
And you should see dating beginning to stream at a rate of 5 Hz. Move the transmitter sticks and verify data is changing.  
You can also do:
```
#!bash
$ rqt_plot /sbus/mappedChannels[0]
```
… to plot the mapped value of channel 1 (which is at index 0 in the array). Channel mapping is by default from 0 to 1000. Set X and Y axes to suitable ranges and see the values change when you move the right transmitter stick left and right (assuming default TX setup).

### Supressing publication of messages
To avoid flooding the ROS network with SBUS messages, publishing can be silenced in two ways:

1. Failsafe  
	If the `silentOnFailsafe` parameter is set to `true`, no messages will be published if the receiver is in failsafe mode. So if the transmitter is switched off, no messages will be published.
2. Enable channel  
	A channel can be configured to switch publishing of messages on and off. Set the `enableChannelNum` parameter to the channel number to use (e.g. 5) and set the `enableChannelProportionalMin` and `enableChannelProportionalMax` parameters to the _proportial values_ (i.e. values from 0.0 to 1.0) of the range in which publishing will be _on_. So if you only want node to publish SBUS messages is channel 5 is above 50%, set `enableChannelNum` to `5`, set `enableChannelProportionalMin` to `0.5` and set `enableChannelProportionalMax` to `1.0`. That way, a switch on the transmitter can be configured to enable or disable teleoperation.


### Parameters
The following parameters are available for configuring the publisher node:

Name | Type | Default value | Description
----|----|----|----
port | String | /dev/ttyTHS2 | Path to the serial port to use
refresh_rate_hz | Integer | 5 | Max publishing frequency
rxMinValue | Integer | 172 | Minimum raw channel value (see section on Calibration)
rxMaxValue | Integer | 1711 | Maximum raw channel value (see section on Calibration)
outMinValue | Integer | 0 | Minimum value for mapped channel values
outMaxValue | Integer | 1000 | Maximum value for mapped channel values
silentOnFailsafe | Boolean | true | If `true`, no messages will be published while the receiver is in failsafe (i.e. the transmitter is turned off)
enableChannelNum | Integer | -1 | Channel number of channel to enable/disable publishing. To disable this feature, use `-1` as channel number.
enableChannelProportionalMin | Double | 0.0 | XXX
enableChannelProportionalMax | Double | 0.0 | XXX

See the [.launch file](https://bitbucket.org/jwrobotics/sbus_serial/src/master/sbus_serial.launch) for a complete example.

## Testing teleoperation using turtlebot-gazebo

Using the `ros-kinetic-turtlebot-gazebo` package and the `sbus_cmd_vel_node` you can test the functionality of a "complete" system.

First, install the Turtlebot package if not already installed:

```
#!bash
$ sudo apt-get install ros-kinetic-turtlebot-gazebo
```

Then launch the Turtlebot/Gazebo simulation:

```
#!bash
$ roslaunch turtlebot_gazebo turtlebot_world.launch
```

This should bring up the Gazebo with the Turtlebot and some furniture. Now, in a different terminal, run the `sbus_cmd_vel_node`. The .launch file already remaps the output topic to `cmd_vel_mux/input/teleop` which the Turtlebot sim expects.

```
#!bash
$ roslaunch sbus_serial sbus_cmd_vel.launch
```

Now zoom around in Gazebo using your RC transmitter.
