## The frame

### The frame doesn't show a new picture

This is often on purpose. Featherframe waits:

- During quiet hours.
- For a second detection of a new species.
- While the first species of the day is on the frame.

> [!TIP]
> To show a picture now, open **Tools** under the preview in your Featherframe webapp, then click **Refresh**, or type a species under **Manual override** and click **Show**.

### The frame doesn't check in

If your frame has a [status light](Build-the-frame#status-light-optional), red means it can't join Wi-Fi and orange means it can't reach the server.

1. Open `http://<your-server>/api/status` and find `mdns.advertised`.
2. If it's `false`, the server can't announce itself on your network. Run `./install.sh` again.
3. If your network blocks this kind of announcement, enter the server's address in the frame:
   1. Hold **KEY2** for 3 seconds.
   2. Connect your phone to **Featherframe-Setup**.
   3. Enter the server's address with `http://` and the port, for example `http://birdnet.local:8181`.

### The frame shows pictures from a different server

If a frame can't reach its own server, it uses any other Featherframe server on your network, like a test copy on a laptop.

1. Stop the other server. The frame returns to its own server.
2. Start any test server with `FEATHERFRAME_NO_MDNS=1` so frames don't find it.

### Audubon's illustrations are missing

Run the download again. It only downloads what's missing.

```bash
~/featherframe/server/.venv/bin/python ~/featherframe/server/scripts/fetch_plates.py
```

## Detection sources

To check your detection source, click **Test connection** in your Featherframe webapp. To set one up, see [Detection sources](Detection-sources).

### BirdWeather

**"Not reachable"**

- Check the station ID. You can paste your station's page URL instead, like `https://app.birdweather.com/stations/12345`. Find it by opening your station on [app.birdweather.com](https://app.birdweather.com).
- The device running the Featherframe webapp must be connected to the internet.

### BirdNET-Pi

BirdNET-Pi sends each detection to Featherframe. The Featherframe webapp shows how many detections have arrived.

**"0 received"**

- In BirdNET-Pi, go to **Tools → Settings → Notifications**. Check that the Apprise URL and notification body match the ones in your Featherframe webapp. Use the copy buttons.
- If you made a new URL in the Featherframe webapp, paste it in again: the old one stops working.
- Send a test notification from BirdNET-Pi, or wait for the next detection.
- If you run Featherframe yourself, BirdNET-Pi must be able to reach it on your network.

### BirdNET-Go

BirdNET-Go sends each detection to Featherframe. The Featherframe webapp shows how many detections have arrived.

**"0 received"**

- In BirdNET-Go, go to **Settings → Notifications → Channels**. Check that **Enable Push Notifications** is ticked, the Featherframe provider is turned on, and its webhook URL matches the one in your Featherframe webapp. Use the copy button.
- If you made a new URL in the Featherframe webapp, paste it in again: the old one stops working.
- Click **Test Provider**, then reload the Featherframe webapp. The play button on a rule doesn't reach Featherframe: BirdNET-Go sends rule tests to its notification bell only. If the Featherframe webapp doesn't show **Test received**, BirdNET-Go can't reach Featherframe. If you run Featherframe yourself, both must be on the same network.

**Test received, but only new species arrive**

- Check the rule on the **Rules** tab: event **Detection Occurred**, action **Push notification**, cooldown **0**. With a cooldown, BirdNET-Go sends one detection per cooldown for all species together.

### Local database

Featherframe reads BirdNET-Pi's database file.

**"Not found" or "Not reachable"**

- Check the file's location. The default is `~/BirdNET-Pi/scripts/birds.db`.
- The file must be on the same device as Featherframe. If BirdNET-Pi runs on another device, use [BirdNET-Pi notifications](Detection-sources#birdnet-pi) instead.
- Check that the file exists and Featherframe can read it: `ls -l ~/BirdNET-Pi/scripts/birds.db`

## Still not working?

[Open an issue](https://github.com/wr/featherframe/issues/new). Include the exact error message and your detection source.
