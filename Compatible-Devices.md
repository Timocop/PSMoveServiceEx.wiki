# 🎥 Playstation 3 Eye
![ps3eye](https://user-images.githubusercontent.com/22834512/228905529-e6d25bad-ba73-467e-8325-769117a4f43b.png)

 * 🟢 **Pros**
   * Up to ``640x480@75Hz`` / ``320x240@187Hz``
   * FOV ``56°`` (Red Dot) / ``75°`` (Blue Dot)
   * Build-in four-capsule microphone array for ``stereo 48Hz audio``.
   * Sells for very cheap on ebay. (~5$)
   * Exposure and gain settings are always available
   * Reaches very high framerates.
   * Adjustable FOV.
   * Precomputed lens distortion since all PSEye cameras are build the same.
 * 🔴 **Cons**
   * Very high USB bandwidth requirements. USB 3.0 5-Gbit and higher is required to run multiple cameras.
   * Hard to get because obsolete and old hardware.
   * No DirectInput by default and requires special drivers (Windows).
   * Raw image stream due to missing MJPG compression.

# 🎥 Generic Webcam
![webcam](https://user-images.githubusercontent.com/22834512/228910185-58ba5431-3ce0-4216-86a3-2382da19cf5c.png)

 * 🟢 **Pros**
   * Available everywhere.
   * High quality webcams for cheap.
   * Wide range of resolution, hertz and FOV.
   * Standardized API using DirectInput.
   * Very low USB bandwidth requirements due to MJPG compression.
* 🔴 **Cons**
   * Some cameras have exposure and gain settings unavailable.
   * Most cameras are limited to 30 fps.
   * Most cameras have automatic adjustments that can not be turned off which makes color tracking near impossible.
   * Requires additional lens distortion calibration because the camera lens differs from camera to camera.
   * High latency.
   * Hue, saturation and value sensitivity might differ from camera to camera.