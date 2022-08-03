### ▶️ CPU and GPU requirements
PSMoveServiceEx is not multi-threaded nor does it do any GPU processing. 
The processing thread that takes care of math, filters, and image processing happens in a single thread.
This means if you want responsive tracking you will need a CPU with fast single cores speeds.

However, if you run other heavy applications - such as SteamVR or Virtual Reality Games - you probably want more CPU Cores otherwise those will bottleneck the PSMS-EX processing thread and worsen the tracking quality.

***

### ▶️ USB requirements

todo

***

### ▶️ Legacy PSMS and PSMS-EX Performance Differences

todo