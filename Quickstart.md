The fastest way to build a Featherframe, from nothing to a picture on your wall. Each step links to its full page.

If you have a ready-made frame, see [Set up your frame](Set-up-your-frame) instead.

## You need

- A detector: [BirdNET-Pi](https://github.com/Nachtzuster/BirdNET-Pi), [BirdNET-Go](https://github.com/tphakala/birdnet-go), or a [BirdWeather](https://www.birdweather.com) station. See [BirdNET hardware](Hardware-BirdNET).
- A screen: an [EE03 or EE02 kit](Hardware-frames), or a [TRMNL, e-reader, or tablet](Other-screens).
- A USB-C cable, and Chrome or Edge on a computer.

## 1. Set up the server

Choose one. See [Install the server](Install-the-server).

**Featherframe Cloud:** join the waitlist at [featherframe.app](https://featherframe.app), and confirm your address from the email it sends. You'll get an invitation by email.

**On your BirdNET device:**

1. SSH into the device, then run:

   ```bash
   git clone https://github.com/wr/featherframe ~/featherframe
   cd ~/featherframe/server
   ./install.sh
   ```

2. Open the address the installer prints, for example `http://birdnet.local:8181`.

**On a NAS or home server:**

1. Download [docker-compose.yml](https://github.com/wr/featherframe/blob/main/docker-compose.yml), and set `TZ` in it to your time zone.
2. In the same folder, run:

   ```bash
   docker compose up -d
   ```

3. Open `http://<your server>:8181`.

## 2. Connect your detector

1. In your Featherframe webapp, go to **Detection source**.
2. Choose your detector, and follow its steps in [Detection sources](Detection-sources).

The Featherframe webapp shows how many detections have arrived.

## 3. Install the firmware

1. Connect the frame to your computer with a USB-C cable.
2. In your Featherframe webapp, in Chrome or Edge, click **⋯** in the **Frames** section, then **USB firmware update**.
3. Choose your kit. On a self-hosted server, click **Open the flasher**.
4. Click **Connect**, and choose your frame's port.
5. Click **Install**, then enter your Wi-Fi details.

## 4. Add the frame

- **Featherframe Cloud:** the frame shows a six-letter code. In the **Frames** section, click **⋯**, then **Pair a frame**, and enter the code.
- **Self-hosted:** click **Add** next to the new frame at the top of the **Frames** section. If the frame shows a six-letter code instead, [connect it to your server](Flash-the-frame#connect-to-your-own-server).

See [Add a frame](Add-a-frame).

## 5. Hang it

1. Put the frame on the wall in portrait orientation.
2. Connect USB-C power.

The frame shows a picture the next time your detector identifies a bird. To show one now, open **Tools** under the preview, type a species under **Manual override**, and click **Show**.

If the frame doesn't show a picture, see [Troubleshooting](Troubleshooting).
