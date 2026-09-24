You install the firmware once over USB. After that, updates install over Wi-Fi.

Frames purchased from [Wells Workshop](https://shop.wells.ee) come pre-flashed and ready to connect to Wi-Fi.

## 1. Install the firmware

1. Connect the frame to your computer with a USB-C cable.
2. Open your Featherframe page in Chrome or Edge.
3. In the **Frames** section, click **⋯**, then **USB firmware update**. If your server is on your BirdNET computer, this opens the installer at [wr.github.io/featherframe](https://wr.github.io/featherframe/).
4. Click **Connect**, and choose your frame.
5. Choose your kit, and click **Install**. To keep the frame's Wi-Fi settings, leave **Erase** off.
6. Enter your Wi-Fi details.

On hosted, if the frame already has the latest firmware and Wi-Fi, step 4 adds it to your account. You don't need to install anything.

Next: [Add the frame](Add-a-frame).

## 2. Update the firmware

- **One frame:** click the frame in the **Frames** list, then click **Update**.
- **Every frame, automatically:** go to **General settings** and turn on automatic updates.

Automatic updates don't remove saved settings unless you choose **Erase device**, it's recommended to keep that setting unchecked unless you want to reset the frame to factory defaults.

## 3. Change Wi-Fi

1. Hold **KEY2** for 3 seconds. The frame creates a Wi-Fi network named **Featherframe-Setup**.
2. Connect your phone to **Featherframe-Setup**.
3. Choose your Wi-Fi network and enter its password.
4. Leave the server address blank. The frame finds your server on its own.

Enter a server address only if your frame can't find the server. Include `http://` and the port, for example `http://birdnet.local:8181`.

## Build it yourself

Install [PlatformIO](https://platformio.org/), connect the frame by USB, and run:

```bash
cd firmware
pio run -t upload           # EE03 grayscale kit
pio run -e ee02 -t upload   # EE02 color kit
pio device monitor          # show the frame's log
```
