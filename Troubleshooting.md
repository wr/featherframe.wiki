## The frame

### The frame doesn't show a new plate

This is often on purpose. Featherframe waits:

- During quiet hours.
- For a second detection of a new species.
- While the first species of the day is on the frame.

To show a plate now, click **Test detection** on your Featherframe page.

### The frame doesn't check in

1. Open `http://<your-server>/api/status` and find `mdns.advertised`.
2. If it's `false`, the server can't announce itself on your network. Run `./install.sh` again.
3. If your network blocks this kind of announcement, enter the server's address in the frame:
   1. Hold **KEY2** for 3 seconds.
   2. Connect your phone to **Featherframe-Setup**.
   3. Enter the server's address with `http://` and the port, for example `http://birdnet.local:8081`.

### The frame shows plates from a different server

If a frame can't reach its own server, it uses any other Featherframe server on your network, like a test copy on a laptop.

1. Stop the other server. The frame returns to its own server.
2. Start any test server with `FEATHERFRAME_NO_MDNS=1` so frames don't find it.

### Plates are missing

Run the plate download again. It only downloads what's missing.

```bash
~/featherframe/server/.venv/bin/python ~/featherframe/server/scripts/fetch_plates.py
```

## Detection sources

To check your detection source, click **Test connection** on your Featherframe page. Featherframe only reads from your detector. It never changes it.

### BirdNET-Pi

Featherframe reads BirdNET-Pi's database file.

**"Not found" or "Not reachable"**

- Check the file's location. The default is `~/BirdNET-Pi/scripts/birds.db`.
- The file must be on the same computer as Featherframe. If BirdNET-Pi runs on another computer, use BirdNET-Go or BirdNET-Pi notifications instead.
- Check that the file exists and Featherframe can read it: `ls -l ~/BirdNET-Pi/scripts/birds.db`

### BirdNET-Go

Featherframe asks BirdNET-Go for new detections.

**"Not reachable"**

- Check the URL. Include `http://`, the address, and the port, with nothing after it. For example: `http://10.0.1.50:8080`.
- From the Featherframe computer, run: `curl http://<birdnet-go-address>/api/v2/detections?numResults=1`
- Both must be on the same network, and no firewall can block the port.

**"Connected, no detections yet"**

- Wait for a detection, or lower the confidence threshold in BirdNET-Go.

### BirdNET-Pi notifications (Apprise)

BirdNET-Pi sends each detection to Featherframe. The test shows how many detections have arrived.

**"0 received"**

- In BirdNET-Pi, go to **Tools → Settings → Notifications**. Check that the Apprise URL and JSON body match your Featherframe page. Use the copy buttons.
- If you set a shared secret, the URL must end with `/<secret>`.
- Send a test notification from BirdNET-Pi, or wait for the next detection.
- Both must be on the same network.

### BirdWeather

Featherframe asks BirdWeather for your station's detections.

**"Not reachable"**

- Check the station ID. You can paste your station's URL from [app.birdweather.com/stations](https://app.birdweather.com/stations).
- The Featherframe computer must be connected to the internet.

## Still not working?

[Open an issue](https://github.com/wr/featherframe/issues/new). Include the exact error message and your detection source.
