## ℹ️ Information
You can link controllers together to create joint-based systems that simulate 6-DoF tracking without optical tracking. These child controllers derive their position by orbiting around the parent controller.

This method is especially beneficial for body tracking, such as for feet, chest, or arms that do not need accurate optical tracking.

 > [!NOTE] 
 > Setting this up in a virtual reality (VR) environment might take some time and configuration. It's recommended to configure these settings while in VR for better accuracy and real-time feedback.

![](https://github.com/user-attachments/assets/b8488686-1ae8-4833-b909-054337b5a5f4)

## ℹ️  Setup
To enable controller attachments, switch the positional filter of the parent controller to `PositionExternalAttachment` using **PSMoveServiceEx Config Tool**.
Virtual controllers already have this filter selected by default and can not be changed.
