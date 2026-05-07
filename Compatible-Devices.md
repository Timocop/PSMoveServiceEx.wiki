# 🎥 PlayStation 3 Eye Camera
![](https://github.com/Timocop/PSMoveServiceEx/assets/22834512/f700b2d5-e950-40b4-bd5f-0032cedac32b)

PlayStation 3 Eyes (aka PSEyes) are the most common and recommended cameras to use with PSMoveServiceEx.
Since they work natively with PSMoveServiceEx, most automation tools such as automatic exposure or automatic color detection will work just fine.
They also allow higher framerates compared to generic webcams (see below) which can reduce the tracking latency greatly.
But because of their very high bandwidth requirements, most people run into issues using more than 2 cameras with high framerates.

If you have a low-end computer with limited USB ports or controllers, you might want to switch to generic webcams.
However, if you got multiple USB controllers in a more mid-range or high-end gaming computer, this is the best option.

> [!NOTE]
> For more information about USB bandwidth and USB controllers, check out [**USB requirements**](https://github.com/Timocop/PSMoveServiceEx/wiki/Hardware-Requirements#%EF%B8%8F-usb-requirements).

There are currently two generations of the PlayStation 3 Eye camera, mainly affecting the lens and internal chip sets.
Both generations however work the same way and have no difference in image quality.
If you want to track infrared emitting devices, the PlayStation 3 Eye Generation 2 is a bad choice, as the IR (Infrared) filter is permanently attached.

| Positives | Negatives |
| --- | --- |
| 🟢 Build-in four-capsule microphone array for ``stereo 48Hz audio`` | 🔴 Very high USB bandwidth requirements. USB 3.0 5-Gbit and higher is required to run multiple cameras |
| 🟢 Used hardware very cheap on ebay | 🔴 Hard to get because of obsolete and old hardware |
| 🟢 Exposure and gain settings are always available | 🔴 No DirectShow by default and requires special drivers (Windows) |
| 🟢 Reaches very high framerates | 🔴 Degraded stream quality due to Bayer filter |
| 🟢 Adjustable FOV | |
| 🟢 Precomputed lens distortion | |
| 🟢 Easy installation and setup | |

## 🔵 PlayStation 3 Eye (Generation 1)

You can identify the PlayStation 3 Eye Generation 1 *(aka PSEye Gen1)* camera by either looking at the lens or the labeling.
The lens should be convex, not flat and the model name should be printed upper case such as "PLAYSTATION Eye".

| ℹ️ Additional Device Information | |
| --- | --- |
| IR (Infrared) Filter | Modular (Removable) |
| Chipset | Separate image Processing and USB communication |
| Resolution | Up to ``640x480@75Hz`` or ``320x240@187Hz`` |
| FOV | ``56°`` (Red Dot) / ``75°`` (Blue Dot) |
| Connection | ``USB 2.0`` *(should always be connected to USB 3.0 5-Gbit or higher when using multiple devices)* |

> [!WARNING]
> Removing the IR (Infrared) filter may result in more color noise due to infrared emitting lights or sun light. Its recommended to keep the filter attached.

## 🔵 PlayStation 3 Eye (Generation 2)

You can identify the PlayStation 3 Eye Generation 2 *(aka PSEye Gen2)* camera by either looking at the lens or the labeling.
The lens should be flat and the model name should be printed camel-case such as "PlayStation Eye".

| ℹ️ Additional Device Information | |
| --- | --- |
| IR (Infrared) Filter | Permanent (Unremovable) ⚠️ |
| Chipset | Combined image processing and USB communication |
| Resolution | Up to ``640x480@75Hz`` or ``320x240@187Hz`` |
| FOV | ``56°`` (Red Dot) / ``75°`` (Blue Dot) |
| Connection | ``USB 2.0`` *(should always be connected to USB 3.0 5-Gbit or higher when using multiple devices)* |


# 🎥 Generic Webcam
![](https://github.com/Timocop/PSMoveServiceEx/assets/22834512/37b272f1-afd5-4d70-8275-8b14ad48a6cf)

> [!WARNING]
> This device is not natively supported by PSMoveServiceEx. [**PSMoveServiceEx - Virtual Device Manager**](https://github.com/Timocop/PSMoveServiceEx-Virtual-Device-Manager) is required to use this device.

Generic webcams will also work with PSMoveServiceEx, however, [**PSMoveServiceEx - Virtual Device Manager**](https://github.com/Timocop/PSMoveServiceEx-Virtual-Device-Manager) is required for webcams to work.
Since every webcam is built differently some additional steps are needed - such as camera lens distortion calibration - to improve tracking quality.
Choosing a webcam is a trial and error process, as there are so many manufacturers that build webcams differently.

> [!NOTE]
> For more information about USB bandwidth and USB controllers, check out [**USB requirements**](https://github.com/Timocop/PSMoveServiceEx/wiki/Hardware-Requirements#%EF%B8%8F-usb-requirements).

| ℹ️ Additional Device Information | |
| --- | --- |
| Resolution | ``1920x1080@30Hz`` or ``640x480@30Hz`` *(usual standard)*  |
| FOV | Usually high FOV |
| Connection| ``USB 2.0`` *(should always be connected to USB 3.0 5-Gbit or higher when using multiple devices)* |


| Positives | Negatives |
| --- | --- |
| 🟢 Camera is sold everywhere | 🔴 Some cameras have exposure and gain settings unavailable |
| 🟢 High-quality webcams for cheap | 🔴 Most cameras are limited to 30Hz |
| 🟢 Wide range of resolution, frequency, and FOV | 🔴 Most cameras have automatic adjustments that can not be turned off which makes color tracking near impossible |
| 🟢 Standardized API using DirectShow | 🔴 Requires additional lens distortion calibration to remove the lens fish-eye effect |
| 🟢 Very low USB bandwidth requirements due to MJPG compression or YUY2 | 🔴 High latency |
| | 🔴 Hue, saturation, and value sensitivity might differ from camera to camera |

# 🎥 PlayStation 4 Stereo Camera
![](https://github.com/Timocop/PSMoveServiceEx/assets/22834512/4fe6d82f-a66e-4f7d-9a03-e0bfb201e749)

> [!NOTE]
> For more information about USB bandwidth and USB controllers, check out [**USB requirements**](https://github.com/Timocop/PSMoveServiceEx/wiki/Hardware-Requirements#%EF%B8%8F-usb-requirements).

> [!WARNING]
> The PlayStation 4 Stereo Camera requires an adapter to be connected to a Computer.
>
> This device is not natively supported by PSMoveServiceEx. [**PSMoveServiceEx - Virtual Device Manager**](https://github.com/Timocop/PSMoveServiceEx-Virtual-Device-Manager) is required to use this device.

The PlayStation 4 Stereo Camera will also work with PSMoveServiceEx but [**PSMoveServiceEx - Virtual Device Manager**](https://github.com/Timocop/PSMoveServiceEx-Virtual-Device-Manager) is required for the camera to work.

| Positives | Negatives |
| --- | --- |
| 🟢 Uses stereoscopic image | 🔴 Limited triangulation and tracking quality |
| 🟢 High framerate and resolution possible | 🔴 Only works on AMD and Intel USB host controllers |
| 🟢 Camera sold in most places | 🔴 High USB bandwidth |
| 🟢 Exposure and gain settings are always available | 🔴 USB adapter required |
| 🟢 Precomputed lens distortion | |
| 🟢 Easy installation and setup | |
| 🟢 High quality image stream | |

| ℹ️ Additional Device Information | |
| --- | --- |
| FOV | 85° |
| Model | ``CUH-ZEY1`` and ``CUH-ZEY2`` |
| Resolution | ``1280x800@60Hz``, ``640x400@120Hz``, ``320x200@240Hz`` or ``160x100@240Hz`` |
| Connection | USB 3.0 *(adapter required)* |


# 🎥 Kinect 360 & Kinect One
![](https://github.com/Timocop/PSMoveServiceEx/assets/22834512/7f807222-112d-4358-9c65-a3b453645092)

> [!NOTE]
> This device only works in combination with third-party software.

> [!CAUTION]
> Limited support or unsupported.

# 🎮 PlayStation Motion Controller
![](https://github.com/Timocop/PSMoveServiceEx/assets/22834512/8d93223b-4101-4797-be23-a4559d3d89a3)

> [!WARNING]
> The model number does not determine the generation of a controller.
>
> PSMoveServiceEx does not support optical drift correction yet. Magnetometer-less controllers will experience yaw drift over time.

PlayStation Motion controllers *(aka PSMoves)* are the recommended controllers to use and are made for 3D pose tracking using the visible light spectrum. 
Those controllers are natively supported in PSMoveServiceEx and it's possible to read IMU data such as gyroscope, accelerometer, - magnetometer when available - and even control the LED bulb and rumble. 

PlayStation Motion controllers do not need any special drivers. Once connected, it will appear as a DirectInput legacy game controller.
A Bluetooth connection is required to use the PlayStation Motion controller on your Computer. So you need a Bluetooth adapter as well. For more information about Bluetooth, check [**Bluetooth requirements**](https://github.com/Timocop/PSMoveServiceEx/wiki/Hardware-Requirements#%EF%B8%8F-bluetooth-requirements).

Currently, there are two versions of PlayStation Motion controllers: PlayStation 3 and PlayStation 4. The version of these controllers can be identified by the sticker on the back of the controller (see below). The PlayStation 3 version of the controller has two Generations. 
Generation 1 of the PlayStation 3 Motion controller has an additional [Magnetometer](https://en.wikipedia.org/wiki/Magnetometer) while Generation 2 has them disabled and the PlayStation 4 Motion controllers have the Magnetometer completely removed. Magnetometer-less controllers experience yaw drift due to missing yaw drift correction using the Magnetometer.

> [!TIP]
> It is recommended to get the PlayStation 3 Generation 1 Motion controller with Magnetometer.

![](https://user-images.githubusercontent.com/22834512/231182515-3d722cd4-d165-41e6-8cb8-cdb84a0f1b2c.png)

## 🔵 PlayStation 3 Motion Controller (Generation 1)

> [!WARNING]
> PlayStation 3 Motion controllers can not be charged with USB wall chargers! They require a data connection so they have to be charged on a computer or docking station.

The PlayStation  3 Motion Controller Generation 1 *(aka PS3 Move Gen1)* is the only controller that has a [Magnetometer](https://en.wikipedia.org/wiki/Magnetometer).

To identify the controller, look at the sticker on the back of the controller and check the model and serial number.
To check if the controller is a PlayStation 3 version, the model should be ``CECH-ZCM1#`` *(whereas # is a random letter)*.
Check the beginning of the long serial number to identify the Generation of the controller. Generation 1 Motion Controllers should start with ``G``, ``0``, ``1`` or ``2``.


| ℹ️ Additional Device Information | |
| --- | --- |
| Frequency | ``120Hz`` *(60Hz real)* |
| Model | ``CECH-ZCM1`` |
| Serial | Starting with ``G******``, ``0******``, ``1******``, ``2******`` |
| Connection | Bluetooth 2.1 or Mini-USB |
| Battery | ~10 hours |
| Sensors | ✅ Gyroscope; ✅ Accelerometer; ✅ Magnetometer |


## 🔵 PlayStation 3 Motion Controller (Generation 2)

> [!WARNING]
> Using this controller may cause yaw to drift over time due to missing Magnetometer.
>
> PlayStation 3 Motion controllers can not be charged with USB wall chargers! They require a data connection so they have to be charged on a computer or docking station.

The PlayStation  3 Motion Controller Generation 2 *(aka PS3 Move Gen2)* is the same as Generation 1 except it has its [Magnetometer](https://en.wikipedia.org/wiki/Magnetometer) disabled.

To identify the controller, look at the sticker on the back of the controller and check the model and serial number.
To check if the controller is a PlayStation 3 version, the model should be ``CECH-ZCM1#`` *(whereas # is a random letter)*.
Check the beginning of the long serial number to identify the Generation of the controller. Generation 2 Motion controllers should start with ``3`` or higher.

| ℹ️ Additional Device Information | |
| --- | --- |
| Frequency | ``120Hz`` *(60Hz real)* |
| Model | ``CECH-ZCM1`` |
| Serial | Starting with ``3******`` or higher. |
| Connection | Bluetooth 2.1 or Mini-USB |
| Battery | ~10 hours |
| Sensors | ✅ Gyroscope; ✅ Accelerometer; ❌ Magnetometer |


## 🔵 PlayStation 4 Motion Controller

 > [!WARNING]
> Using this controller may cause yaw to drift over time due to missing Magnetometer.
 
The PlayStation 4 Motion Controller *(aka PS4 Move)* is a new revision compared to the PlayStation 3 Motion Controller.
The controller itself is more lightweight compared to its earlier versions and instead of connecting it with Mini-USB, it requires Micro-USB just like most devices nowadays. This also means it can be charged with generic USB wall chargers where as older versions can not.

To identify the controller look at the sticker on the back of the controller and check the model and serial number.
To check if it is a PlayStation 4 version, the model should be ``CECH-ZCM2#`` *(whereas # is a random letter)*.

| ℹ️ Additional Device Information | |
| --- | --- |
| Frequency | ``1200Hz`` *(600Hz real)* |
| Model | ``CECH-ZCM2`` |
| Serial | ``3******`` and higher. |
| Connection | Bluetooth 4.0 or Micro-USB |
| Battery | ~10 hours |
| Sensors | ✅ Gyroscope; ✅ Accelerometer; ❌ Magnetometer |


# 🎮 DualShock 4 Controller
![](https://github.com/user-attachments/assets/39767bbf-60b1-47a5-a756-265d9624fb07)

> [!WARNING]
> Using this controller may cause yaw to drift over time due to missing Magnetometer.

> [!CAUTION]
> Limited support or unsupported.


# 🎮 Xbox Controller (XInput Devices)
![](https://github.com/Timocop/PSMoveServiceEx/assets/22834512/f2679b16-cbd6-4257-823d-a7446f8388c6)

> [!WARNING]
> This device does not have any optical tracking capabilities. Adding a LED bulb is required for positional tracking.
>
> This device does not have an IMU (Inertial measurement unit) for rotation. Adding a remote IMU is required to enable rotation.

> [!CAUTION]
> Limited support or currently unsupported.


# 🎮 PlayStation Move Navigation Controller
![](https://github.com/Timocop/PSMoveServiceEx/assets/22834512/00f7e569-37f1-40fd-8112-3810fe073285)

> [!WARNING]
> This device does not have any optical tracking capabilities. Adding a LED bulb is required for positional tracking.
>
> This device does not have an IMU (Inertial measurement unit) for rotation. Adding a remote IMU is required to enable rotation.

> [!CAUTION]
> Limited support or currently unsupported.


# 👓 PlayStation VR Head-Mounted Display
![](https://github.com/Timocop/PSMoveServiceEx/assets/22834512/c6e9a5e8-3d0c-40eb-9dde-c5e14a484183)

> [!WARNING]
> As of now, not all of the build-in LEDs are not used for tracking due to limitations. Either enable the center LED or add a LED bulb onto the device to enable positional tracking.
>
> Using this Head-Mounted Display may cause yaw to drift over time due to missing Magnetometer.

The official PlayStation VR head-mounted display is natively supported since ``PSMoveServiceEx v0.23``.
To install all necessary drivers you need to use [**PSMoveServiceEx - Virtual Device Manager**](https://github.com/Timocop/PSMoveServiceEx-Virtual-Device-Manager).

| ℹ️ Hardware Setup | Layout |
| --- | --- |
| Desktop | ![](https://github.com/user-attachments/assets/17972408-2820-4188-8ecd-020fa6ee25e5) |
| PlayStation | ![](https://github.com/Timocop/PSMoveServiceEx/assets/22834512/f594f6ee-7d1a-4cd2-91cc-026f43594f1b) |

| ℹ️ Additional Device Information | |
| --- | --- |
| Frequency | ``1000Hz`` |
| Model | ``CUH-ZVR1`` (Generation 1) / ``CUH-ZVR2`` (Generation 2) |
| Connection | USB 2.0, HDMI |
| Sensors | ✅ Gyroscope; ✅ Accelerometer; ❌ Magnetometer |
| Display | OLED |
| Resolution | 1920x1080 (960x1080 per eye) |
| FOV | ~100° |
| Additional hardware | Processor Unit |


# 📱 Phone
![](https://github.com/Timocop/PSMoveServiceEx/assets/22834512/1edef57b-e459-4c1f-a5fd-ae99aed66b1a)

> [!WARNING]
> This device does not have any optical tracking capabilities. Adding a LED bulb is required for positional tracking.
>
> This device is not natively supported by PSMoveServiceEx. [**PSMoveServiceEx - Virtual Device Manager**](https://github.com/Timocop/PSMoveServiceEx-Virtual-Device-Manager) is required to use this device.
>
> Installing the [moveTrackVR](https://github.com/Timocop/moveTrackVR)/[owoTrackVR](https://github.com/abb128/owoTrackVRSyncMobile) app onto the device is required to read IMU sensor data.
>
> Phone standby can cause issues. You may need to disable screen timeout and standby while use.

By adding bulbs onto android or iOS phones you can create simple and compact optical trackers. Due to missing input methods, this method is exclusively used to create full body or head-mounted display trackers (such as for PhoneVR). 

Use the [moveTrackVR](https://github.com/Timocop/moveTrackVR)/[owoTrackVR](https://github.com/abb128/owoTrackVRSyncMobile) app to connect to [**PSMoveServiceEx - Virtual Device Manager**](https://github.com/Timocop/PSMoveServiceEx-Virtual-Device-Manager).

> [!TIP]
> The [moveTrackVR](https://github.com/Timocop/moveTrackVR) app is recommended to use for best compability. Unless you are using iOS.

| ℹ️ Additional Device Information | |
| --- | --- |
| Frequency | ``100Hz`` |
| Connection | WiFi 2.4 Ghz and 5 Ghz |
| Battery | Roughly estimated 6 hours _(depending on the phones hardware and software)_ |
| Sensors | ✅ Gyroscope; ✅ Accelerometer; ❓ Magnetometer |

# 📱 SlimeVR
![](https://github.com/Timocop/PSMoveServiceEx/assets/22834512/bb2b2fb1-c7fb-47d3-a689-ab30fce7f91b)

> [!WARNING]
> This device does not have any optical tracking capabilities. Adding a LED bulb is required for positional tracking.
>
> This device is not natively supported by PSMoveServiceEx. [**PSMoveServiceEx - Virtual Device Manager**](https://github.com/Timocop/PSMoveServiceEx-Virtual-Device-Manager) is required to use this device.
>
> Magnetometer is disabled by default and needs to be enabled manually. This device will have yaw drift over time with magnetometer disabled.
>
> Future SlimeVR ESP firmware updates may be incompatible. Use the [PSMoveServiceEx-SlimeVR-Tracker-ESP](https://github.com/Timocop/PSMoveServiceEx-SlimeVR-Tracker-ESP) firmware instead.
 
By adding bulbs onto SlimeVR trackers you can create simple and compact optical trackers. Due to missing input methods, this method is exclusively used to create full body or head-mounted display trackers (such as for PhoneVR).

> [!TIP]
> It is recommended to use the custom [PSMoveServiceEx-SlimeVR-Tracker-ESP](https://github.com/Timocop/PSMoveServiceEx-SlimeVR-Tracker-ESP) firmware instead to ensure optimal compatibility and performance. Use the official SlimeVR documentation to know how to flash the firmware to your device.

| ℹ️ Additional Device Information | |
| --- | --- |
| Frequency | ``100Hz`` |
| Connection | WiFi 2.4 Ghz |
| Battery | ~15 hours just IMU / ~8 hours with LED _(reference is a 1000mAh battery)_ |
| Sensors | ✅ Gyroscope; ✅ Accelerometer; ❓ Magnetometer |

