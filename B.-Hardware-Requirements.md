## ▶️ CPU and GPU requirements

PSMoveServiceEx is not multi-threaded nor does it do any GPU processing. 
The processing thread that takes care of math, filters, and image processing happens in a single thread.
This means if you want responsive tracking you will need a CPU with fast single cores speeds.

However, if you run other heavy applications - such as SteamVR or Virtual Reality Games - you probably want more CPU Cores otherwise those will bottleneck the PSMS-EX processing thread and worsen the tracking quality.

#

🔵 **Tested CPUs:**
 * 🟥 **AMD**
   * ✔️ Ryzen 5 3600 6-Core Processor
   * ✔️ Ryzen 7 5700X 8-Core Processor
 * 🟦 **Intel**
   * ✔️ i7 8700K 6-Core Processor

## ▶️ Bluetooth requirements
> ℹ️ This section only applies to PSmove controllers!

PSmove controllers are mainly connected via Bluetooth. Normally there should be no problem connecting devices over Bluetooth, however, users still report that PSmove controllers - especially PS4 PSmove controllers - still have trouble connecting.
It's recommended to connect Playstation Move hardware to only supported devices which are listed and tested below.

#

🔵 **Bluetooth Minimum Requirements:**
* 🎮 **`PSmove (PS3 Gen1 & Gen2)`** Bluetooth 2.1
* 🎮 **`PSmove (PS4)`** Bluetooth 4.0 *(Needs confirmation)*

#

🔵 **Bluetooth Receivers Tested:**
 * ✔️ **`USB`** ASUS USB-BT400 - Bluetooth 4.0 - *(Confirmed to work)*
 * ✔️ **`USB`** Mpow BH456A - Bluetooth 5.0 - *(Confirmed to work)*
 * ✔️ **`USB`** Trust 17772 - Bluetooth 3.0 - *(Confirmed to work)*
 * ⚠️ **`USB`** Trust 18187 - Bluetooth 4.0 - *(Untested but should work the same as Trust 17772)*
 * ⚠️ **`USB`** ASUS USB-BT500 - Bluetooth 5.0 - *(Untested but should work the same as ASUS USB-BT400)*
 * ⚠️ **`USB`** Generic Adapter - *(Any generic adapter should work as long they do not need special drivers)*
 * ❌ **`On-Board`** Generic - ***(Not recommended)***

#

🔵 **Bluetooth Bandwidth:**
 * 🟦 Bluetooth 3.0
   * 🎮 **`PSmove (PS3 Gen1 & Gen2)`** Up to 2 controllers.
   * 🎮 **`PSmove (PS4)`** *Unknown. Probably does not work.*
 * 🟦 Bluetooth 4.0
   * 🎮 **`PSmove (PS3 Gen1 & Gen2)`** Up to 3 controllers.
   * 🎮 **`PSmove (PS4)`** Up to 2 controllers.
 * 🟦 Bluetooth 5.0
   * 🎮 **`PSmove (PS3 Gen1 & Gen2)`** Up to 6 controllers.
   * 🎮 **`PSmove (PS4)`** Up to 4 controllers.

## ▶️ USB requirements
 > ℹ️ This section only applies to Cameras (Playstation Eyes and generic Webcams)!

Running multiple cameras at once requires huge amount of bandwidth. Make sure your PC at least has one or more USB 3.0 (5 Gbit) Controllers either On-Board or using PCI-Express USB cards.
There is also a very big misconception that people think that more USB ports means more bandwidth!
The bandwidth is limited by the USB controller chip to which the ports are connected to. 
**So adding more ports - like with USB Hubs - on the same USB controller does not increase the bandwidth!** 
The only way to increase USB bandwidth is to change your Mainboard or by adding a PCI-Express USB card.

>⚠️ **If you want to expand your USB bandwidth with a PCI-Express USB card make sure you read carefully what controller chips they use!**
**Only get a PCI-Express USB card with already tested chip vendors listed below!**

#

🔵 **Tested USB Vendors:**
 * ✔️ **`On-Board`** AMD - USB 3.1 (10Gbit)
 * ✔️ **`On-Board`** Intel - USB 3.1 (10Gbit)
 * ✔️ **`PCI`** VLI - USB 3.0 (5Gbit)
 * ✔️ **`PCI`** Renesas / NIC - USB 3.0 (5Gbit)
 * ⚠️ **`PCI`** Fresco - USB 3.0 (5Gbit) - *(Some people reported issues with Fresco controllers)*
 * ❌ **`On-Board & PCI`** ASmedia - USB 3.2 (20Gbit) - *(Known for being incompatible with devices such as Playstation Eyes!)*
   * ⚠️ **ASRock mainboards usually ship with On-Board ASmedia USB 3.2 (20Gbit) controllers.**
   * ⚠️ **Most modern Gaming mainboards usually ship with On-Board ASmedia USB 3.2 (20Gbit) controllers.**

# 

🔵 **Playstation Eye Bandwidth:**

Unlike Webcams that use MJPG to compress their streams to reduce USB load, Playstation Eyes have uncompressed raw streams that require huge amount of USB bandwidth to run.
There have been attempts to try to reduce the USB load for Playstation Eyes. For example, going from RGB to Bayer filter which reduced the USB load by half.
However, even with that filter, without MJPG, you will most likely run into bandwidth issues connecting more than 3 Playstation Eyes on one USB controller.
You can decrease the Camera Hz to reduce USB load in cost of higher tracking latency. It is advised to not go below 30 Hz.

#

🔵 **USB Controller Limits:**

The amount of Playstation Eyes you can run on tested USB controllers on different resolutions and framerates:

 * 🖥️ USB 3.1 (10Gbit) - **AMD / Intel**
   * ✔️ `3x` 480p @ 30Hz
   * ✔️ `3x` 480p @ 40Hz
   * ✔️ `2x` 480p @ 50Hz
   * ✔️ `2x` 480p @ 60Hz
   * ⚠️ `1x` 480p @ 75Hz *(Mildly corrupted stream)*
   * ✔️ `8x` 240p @ 75Hz
 * 🖥️ USB 3.0 (5 Gbit) - **VLI**
   * ✔️ `3x` 480p @ 30Hz
   * ✔️ `2x` 480p @ 40Hz
   * ✔️ `2x` 480p @ 50Hz
   * ✔️ `1x` 480p @ 60Hz
   * ❌ `0x` 480p @ 75Hz
   * ✔️ `8x` 240p @ 75Hz
 * 🖥️ USB 3.0 (5 Gbit) - **Renesas / NIC**
   * ✔️ `3x` 480p @ 30Hz
   * ✔️ `3x` 480p @ 40Hz
   * ✔️ `2x` 480p @ 50Hz
   * ✔️ `2x` 480p @ 60Hz
   * ⚠️ `1x` 480p @ 75Hz *(Mildly corrupted stream)*
   * ✔️ `8x` 240p @ 75Hz
 * 🖥️ USB 3.0 (5 Gbit) - **Fresco**
   * ⚠️ *Untested but should be the same as VLI*
 * 🖥️ USB 3.2 (20 Gbit) - **ASmedia**
   * ❌ **Not compatible!**


## ▶️ Legacy PSMS and PSMS-EX Performance Differences
There have been major performance improvements during the development of PSMoveServiceEx. Compared to Legacy PSMoveService, PSMoveServiceEx has a performance increase of approx +200%.

#

🔵 **Detailed Testing**

**Tested:**
 * 🟥 Ryzen 5 3600 6-Core Processor
 * 🎮 3 PSmove Gen1 controllers
 * 🎥 6 Playstation Eyes *(480p@60Hz)*

**Result:**
 * 🖥️ Legacy PSMoveService:
   * ⏯️ `All Visible` ~18% CPU usage
   * ⏹️ `All Hidden` ~50% CPU usage

[Legacy PSMoveService Video](https://user-images.githubusercontent.com/22834512/182516860-06982b18-4818-4df5-aa18-85c993fb3732.mp4)

 * 🖥️ PSMoveServiceEx:
   * ⏯️ `All Visible` ~12% CPU usage
   * ⏹️ `All Hidden` ~15% CPU usage

[PSMoveServiceEx Video](https://user-images.githubusercontent.com/22834512/182515121-e6ec6b0c-4894-4636-9df4-7fa1729de338.mp4)

 > ℹ️ This test has been made with an older version of PSMoveServiceEx!

#

 > **⚠️ This page is still work in progress!**