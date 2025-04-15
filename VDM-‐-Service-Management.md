# ℹ️ Virtual Device Manager - Service Management
![](https://github.com/user-attachments/assets/d2e3db97-b310-42d7-bbb2-4f028ddf5f22)

## 🔵 Management Area

### **1️⃣ Status Indicator**
| Name | Description |
| ---- | ---- |
| 🟥 Service Disconnected          | PSMoveServiceEx is not running and not connected. |
| 🟧 Connecting to Service...      | Is attempting to connect to PSMoveServiceEx to start the data communication between Service and VDM. |
| 🟩 Service Connected             | Successfully connected to PSMoveServiceEx and receiving data. |
| 🟧 Service Connected with Issues | Successfully connected to PSMoveServiceEx and receiving data but the Virtual Device Manager runtime diagnostics found some issues that are currently unresolved. Its advised to use ``Logs and Diagnostics`` to check for any issues with your configuration. |

### **2️⃣ Service Control**

| Name | Description |
| ---- | ---- |
| Run Service | Will run PSMoveServiceEx (if the service path has been set). |
| Restart Service | Will restart PSMoveServiceEx (if the service path has been set). |
| Stop Service | Stops PSMoveServiceEx if the process is running |
| Set Service Path... | Sets the path for PSMoveServiceEx. Setting the path for PSmoveServiceEx is required to Start/Stop the service and to read the service logs for diagnostics. |

### **3️⃣ Configuration**

| Name | Description |
| ---- | ---- |
| Run Config Tool | Will run PSMoveServiceEx Config Tool (if the service path has been set). |
| Close Config Tool | Stops PSMoveServiceEx Config Tool if the process is running. |

### **4️⃣ Management**

| Name | Description |
| ---- | ---- |
| Install PlayStation Eye Drivers | Installs necessary drivers for the ``PlayStation Eye``. This is required if your want to use PlayStation Eye cameras with PSMoveServiceEx. |
| Uninstall PlayStation Eye Drivers | Removes all PlayStation Eye drivers. |
| Install PlayStation Stereo Camera Drivers | Installs necessary drivers for the ``PlayStation 4 Stereo Camera``. This is required if your want to use PlayStation 4 stereo cameras with PSMoveServiceEx and Virtual Device Manager. |
| Uninstall PlayStation Stereo Camera Drivers | Removes all PlayStation 4 Stereo drivers. |
| Manage Connected Devices | Manage all connected devices that are supported by PSMoveServiceEx and Virtual Device Manager. |

### **5️⃣ Help and Troubleshooting**

| Name | Description |
| ---- | ---- |
| Logs and Diagnostics | Generate a diagnostics report to find any issues with your configuration. When requested by the support you can share the diagnostics report as well to get better assistance to solving issues. |
| Factory Reset PSMoveService | Removes all legacy PSMoveService/PSMoveServiceEx configuration files to start from scratch. |
| Factory Reset Virtual Device Manager | Removes all Virtual Device Manager configuration files to start from scratch. |
| Reinstall PSMoveServiceEx | Downloads and installs PSMoveServiceEx into the Virtual Device Manager directory (Virtual Device Manager will restart). |
| Reinstall Virtual Device Manager | Downloads and installs Virtual Device Manager (Virtual Device Manager will restart). |

### **6️⃣ Available Service Devices**
Shows all available service devices when connected to PSMvoeServiceEx, such as controllers, head-mounted displays and trackers.

### **7️⃣ Service Performance Graph**
Displays the current update frequency of all service devices when connected.
