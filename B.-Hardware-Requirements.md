### ▶️ CPU and GPU requirements
PSMoveServiceEx is not multi-threaded nor does it do any GPU processing. 
The processing thread that takes care of math, filters, and image processing happens in a single thread.
This means if you want responsive tracking you will need a CPU with fast single cores speeds.

However, if you run other heavy applications - such as SteamVR or Virtual Reality Games - you probably want more CPU Cores otherwise those will bottleneck the PSMS-EX processing thread and worsen the tracking quality.

**Tested CPUs:**
 * 🟥 **AMD**
   * ✔️ Ryzen 5 3600  6-Core
   * ✔️ Ryzen 7 5700X 8-Core
 * 🟦 **Intel**
   * ❌ No Data (should work on any +6 Core CPU)

***

### ▶️ Bluetooth requirements

todo

***

### ▶️ USB requirements

todo

***

### ▶️ Legacy PSMS and PSMS-EX Performance Differences
There have been major performance improvements during the development of PSMoveServiceEx. Compared to Legacy PSMoveService, PSMoveServiceEx has a performance increase of approx +200%.

***
**Detailed Testing**

**Tested:**
 * 🎮 3 PSmove controllers
 * 🎥 6 Playstation Eyes *(480p@60Hz)*

**Result:**
 * Legacy PSMoveService:
   * Visible: ~18% CPU usage
   * Hidden: ~50% CPU usage
 * PSMoveServiceEx:
   * Visible: ~12% CPU usage
   * Hidden: ~15% CPU usage

ℹ️ This test has been made with an older version of PSMoveServiceEx!

**Legacy PSMoveService**

[UntimelyFlawedGiantschnauzer.mp4](https://giant.gfycat.com/UntimelyFlawedGiantschnauzer.mp4)

[2021-10-18_15-50-01.webm](https://user-images.githubusercontent.com/22834512/182516715-8038024b-36df-4c61-91d9-fc29c6ea16e2.webm)

**PSMoveServiceEx**

[182515121-e6ec6b0c-4894-4636-9df4-7fa1729de338.mp4](https://user-images.githubusercontent.com/22834512/182515121-e6ec6b0c-4894-4636-9df4-7fa1729de338.mp4)



**⚠️ This page is still work in progress!**