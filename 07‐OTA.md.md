# OTA Firmware Upgrade

Open `ota.html` (or **OTA** in the web menu).

## Steps
1. **Build** the firmware (`.bin`) in PlatformIO.
2. In OTA page, click **Choose File** and select the new `.bin`.
3. Click **Upload / Flash**.
4. Wait for the progress bar; the device will **reboot** when finished.

### Notes
- Don’t power‑cycle during upload.
- Keep a **stable Wi‑Fi** connection.
- After reboot, verify the **version** on the dashboard.
- If OTA fails, do a **wired flash** once, then try OTA again.

![OTA — placeholder](https://raw.githubusercontent.com/MacGyverr/ShelfClock-v2/main/diagrams/PLACEHOLDER_ota.png)
