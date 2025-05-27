## ℹ️ Virtual-Mode and Direct-Mode
You can choose between Virtual-Mode and Direct-Mode display configuration in the `PlayStation VR Management` section.
Make sure your PlayStation VR is properly connected and all drivers installed otherwise the display mode selection will fail.

![](https://github.com/user-attachments/assets/d1baf791-fc9a-4f7b-82ad-7269a4fc5723)

> [!WARNING] 
> Direct Mode is currently only supported on AMD and Intel graphics cards, and requires SteamVR to function.

> [!TIP]
> It is recommended to use the **Virtual-Mode** display configuration as it is the most compatible mode.

## ℹ️ Enable and Disable Direct-Mode in SteamVR

If everything is set up, Direct-Mode configuration selected and SteamVR including OSC is running, you should see your Head-Mounted Display appear with an `SteamVR Fail 422` error.

![](https://github.com/user-attachments/assets/ea73c303-d46d-4a07-be6c-23319e01009b)

To enable Direct-Mode for the enable Head-Mounted Display open the SteamVR menu, click `Developers`, `Developer Settings` and then `Enable Direct Display Mode`.
If you enabled Direct-Mode via SteamVR prior and it does not work anymore (for example if you rebooted your computer or PlayStation VR), make sure you click `Disable Direct Display Mode` before enabling it again.

_See: https://help.steampowered.com/en/wizard/HelpWithGameIssue/?appid=250820&issueid=374&nodeid=39&return_nodeid=71_

![](https://github.com/user-attachments/assets/7f243bdb-e354-4b36-85b1-1db904e884ee)
![](https://github.com/user-attachments/assets/a07983be-f0e0-42a2-a794-472f60d46908)

> [!WARNING] 
> If you want to switch to Virtual-Mode you need to disable Direct-Mode in SteamVR first by clicking `Disable Direct Display Mode`. Otherwise you will be unable to switch modes or install any other configuration