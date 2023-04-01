# 🎥 Playstation 3 Eye
![ps3eye](https://user-images.githubusercontent.com/22834512/228905529-e6d25bad-ba73-467e-8325-769117a4f43b.png)

Playstation 3 Eyes (aka PSEyes) are the most common and recommended cameras to use with PSMoveServiceEx.
Since they work natively with PSMoveServiceEx, most automation tools such as automatic exposure or automatic color detection will work just fine.
They also allow higher framerates compared to generic webcams (see below) which can reduce the tracking latency greatly.
But because of their very high bandwidth requirements, most people run into issues using more than 2 cameras with high framerates.

If you have a low-end computer with limited USB ports or controllers, you might want to switch to generic webcams.
However, if you got multiple USB controllers in a more mid-range or high-end gaming computer, this is the best option.

> ℹ️  For more information about USB bandwidth and USB controllers, check out [USB requirements](https://github.com/Timocop/PSMoveServiceEx/wiki/Hardware-Requirements#%EF%B8%8F-usb-requirements).

 * 🟢 **Pros**
   * Up to ``640x480@75Hz`` / ``320x240@187Hz``.
   * FOV ``56°`` (Red Dot) / ``75°`` (Blue Dot).
   * Build-in four-capsule microphone array for ``stereo 48Hz audio``.
   * Sells for very cheap (~5$) on ebay.
   * Exposure and gain settings are always available.
   * Reaches very high framerates.
   * Adjustable FOV.
   * Precomputed lens distortion since all PSEye cameras are built the same.
 * 🔴 **Cons**
   * Very high USB bandwidth requirements. USB 3.0 5-Gbit and higher is required to run multiple cameras.
   * Hard to get because of obsolete and old hardware.
   * No DirectInput by default and requires special drivers (Windows).
   * Raw image stream due to missing MJPG compression.

# 🎥 Generic Webcam
![webcam](https://user-images.githubusercontent.com/22834512/228910185-58ba5431-3ce0-4216-86a3-2382da19cf5c.png)

Generic webcams will also work with PSMoveServiceEx, however, [PSMoveServiceEx - Virtual Device Manager](https://github.com/Timocop/PSMoveServiceEx-Virtual-Device-Manager) is required to get webcams to work.
Since every webcam is built differently some additional steps are needed - such as camera lens distortion calibration - to improve tracking quality.

> ℹ️  For more information about USB bandwidth and USB controllers, check out [USB requirements](https://github.com/Timocop/PSMoveServiceEx/wiki/Hardware-Requirements#%EF%B8%8F-usb-requirements).

 * 🟢 **Pros**
   * Available everywhere.
   * High-quality webcams for cheap.
   * Wide range of resolution, hertz, and FOV.
   * Standardized API using DirectInput.
   * Very low USB bandwidth requirements due to MJPG compression.
* 🔴 **Cons**
   * Some cameras have exposure and gain settings unavailable.
   * Most cameras are limited to 30Hz.
   * Most cameras have automatic adjustments that can not be turned off which makes color tracking near impossible.
   * Requires additional lens distortion calibration because the camera lens differs from camera to camera.
   * High latency.
   * Hue, saturation, and value sensitivity might differ from camera to camera.

# 🎥 Playstation 4 Stereo Camera
![PS4Cams](https://user-images.githubusercontent.com/22834512/228997882-6ff4c8d2-aeb4-4cde-96ab-aaf39479c672.png)

> ⚠️ **This device is not yet supported by PSMoveServiceEx!**

todo

# 🎥 Kinect 360 & Kinect One
![Kinects](https://user-images.githubusercontent.com/22834512/228997932-e958a0b8-ffd8-4d2c-b8b3-ed2be209f3be.png)

> ℹ️ This device only works in combination with third-party software.

> ⚠️ **This device is not yet supported by PSMoveServiceEx!**

todo

# 🎮 Playstation Motion/Move
![psmove](https://user-images.githubusercontent.com/22834512/228964771-b91a9c8d-1988-4b28-b27e-6a694ac73b77.png)

todo

# 📱 Phone
![phone](https://user-images.githubusercontent.com/22834512/228965950-e8063970-c7ce-4f84-aa4d-2566e5178435.png)

todo

# 📱 SlimeVR
![slimevr](https://user-images.githubusercontent.com/22834512/228965961-f910cad4-c681-41fd-899b-f15b9bcac714.png)

todo

#

> **⚠️ This page is still work in progress!**