Find what your frame is showing, or what isn't working. [Your frame](Your-frame) explains each screen and light color.

## The frame

### Nothing on the screen

- Check that the USB-C cable is in and the outlet has power. With no power, the light is off.
- E-paper keeps its last picture with the power off, so an old picture doesn't mean the frame is on.
- The EE02 takes about 15 seconds to show its first screen.

### The Wi-Fi setup page doesn't open

1. Stay connected to **Featherframe-Setup**, even if your phone says it has no internet.
2. Go to `http://192.168.4.1` in your phone's browser.

### The frame can't join your Wi-Fi

- The frame needs 2.4 GHz Wi-Fi. If your router is 5 GHz only, turn on 2.4 GHz in its settings.
- Check the password: hold **KEY2** for 3 seconds, join **Featherframe-Setup**, and enter it again.
- If you have a new router or moved, see [Change Wi-Fi](#change-wi-fi).

### Can't reach server

The frame is on Wi-Fi but can't reach Featherframe. It keeps trying by itself.

- Check that other devices on the same Wi-Fi can reach the internet.
- Networks that need a sign-in page, like some offices and hotels, don't work.

### The code expired

A setup code works for a day, and the frame says when it expires. The frame then shows a new one within a minute. Scan the new one.

### The picture doesn't change

This is often on purpose. See [When the picture changes](Your-frame#when-the-picture-changes).

## Your account

### The sign-in email doesn't arrive

- Check your spam folder.
- A sign-in link is sent only to the email you set up with. The page says the same thing either way, so check you typed the same address.
- A sign-in link works once, for 15 minutes. To get a new one, go to [cloud.featherframe.app](https://cloud.featherframe.app) and enter your email again.

### You set up with the wrong email

Your phone stays signed in for 30 days after setup. Before then:

1. In your Featherframe webapp, go to **Settings** → **General**.
2. Enter the right email, and click **✓**.
3. Click the link sent to the new address.

After 30 days, email [help@featherframe.app](mailto:help@featherframe.app).

### The confirmation link expired

The link in **Confirm your email for Featherframe** works for 7 days. Sign in, then click **Resend** in the notice at the top of your Featherframe webapp.

## Detection sources

To check your detection source, click **Test connection** in your Featherframe webapp. To set one up, see [Detection sources](Detection-sources).

### BirdWeather

**"Not reachable"**

- Check the station ID. You can paste your station's page URL instead, like `https://app.birdweather.com/stations/12345`. Find it by opening your station on [app.birdweather.com](https://app.birdweather.com).
- If you run Featherframe yourself, its device must be connected to the internet.

### BirdNET-Pi

BirdNET-Pi sends each detection to Featherframe. The Featherframe webapp shows how many detections have arrived.

**"Waiting for the test"**

- In BirdNET-Pi, go to **Tools → Settings → Notifications**. Check that the Apprise URL and notification body match the ones in your Featherframe webapp. Use the copy buttons.
- If you made a new URL in the Featherframe webapp, paste it in again: the old one stops working.
- Send a test notification from BirdNET-Pi, or wait for the next detection.
- If you run Featherframe yourself, BirdNET-Pi must be able to reach it on your network.

### BirdNET-Go

BirdNET-Go sends each detection to Featherframe. The Featherframe webapp shows how many detections have arrived.

**"Waiting for the test"**

- In BirdNET-Go, go to **Settings → Notifications → Channels**. Check that **Enable Push Notifications** is ticked, the Featherframe provider is turned on, and its webhook URL matches the one in your Featherframe webapp. Use the copy button.
- If you made a new URL in the Featherframe webapp, paste it in again: the old one stops working.
- Click **Test Provider**, then reload the Featherframe webapp. The play button on a rule doesn't reach Featherframe: BirdNET-Go sends rule tests to its notification bell only. If the Featherframe webapp doesn't show **Test received**, BirdNET-Go can't reach Featherframe. If you run Featherframe yourself, both must be on the same network.

**Test received, but only new species arrive**

- Check the rule on the **Rules** tab: event **Detection Occurred**, action **Push notification**, cooldown **0**. With a cooldown, BirdNET-Go sends one detection per cooldown for all species together.

## Move, give away, or reset a frame

### Change Wi-Fi

1. Hold **KEY2** for 3 seconds. The frame opens **Featherframe-Setup**, and the light breathes blue.
2. On your phone, join **Featherframe-Setup**.
3. Tap **Configure WiFi**, then enter the new network's name and password. Leave **Server URL (optional)** as it is.
4. Tap **Save**.

If you don't finish within 10 minutes, the frame goes back to its old network.

### Give the frame away

1. In your Featherframe webapp, click the frame in the **Frames** list, then click **Remove**.
2. The frame shows a new setup code. The new owner follows [Set up your frame](Set-up-your-frame).

### Forget Wi-Fi

Hold **KEY2** while you plug the frame in. It forgets its Wi-Fi and opens **Featherframe-Setup**. It stays in your account.

### Reset everything

For a frame you built: the USB installer's **Erase** option clears everything the frame has saved. See [Flash the frame](Flash-the-frame).

> [!CAUTION]
> Don't erase a frame from Wells Workshop. After an erase, a new owner can't set it up on Featherframe Cloud without help, though your own account can still add it with **Pair a frame**. To hand it on, [give it away](#give-the-frame-away) instead.

## Your own server

### The frame doesn't find your server

- If the frame shows a six-letter code, it's looking for Featherframe Cloud. [Connect it to your server](Flash-the-frame#connect-to-your-own-server).
- Otherwise, open `http://<your-server>/api/status` and find `mdns.advertised`. If it's `false`, read `mdns.error` beside it. `disabled` means the server was started with this turned off. `zeroconf not installed` means run `./install.sh` again.
- If your network blocks this kind of announcement, enter the server's address in the frame. See [Connect to your own server](Flash-the-frame#connect-to-your-own-server).

### The frame shows pictures from a different server

If a frame can't reach its own server, it uses any other Featherframe server on your network, like a test copy on a laptop.

1. Stop the other server. The frame returns to its own server.
2. Start any test server with `FEATHERFRAME_NO_MDNS=1` so frames don't find it.

### Illustrations are missing

Run the download again. It only downloads what's missing.

```bash
~/featherframe/server/.venv/bin/python ~/featherframe/server/scripts/fetch_plates.py
```

### Local database: "Not reachable"

- Check the file's location. The default is `~/BirdNET-Pi/scripts/birds.db`.
- The file must be on the same device as Featherframe. If BirdNET-Pi runs on another device, use [BirdNET-Pi notifications](Detection-sources#birdnet-pi) instead.
- Check that the file exists and Featherframe can read it: `ls -l ~/BirdNET-Pi/scripts/birds.db`

## Get help

- **Featherframe Cloud:** email [help@featherframe.app](mailto:help@featherframe.app). Say what the screen shows and the color of the light.
- **Self-hosted, or a frame you built:** [open an issue](https://github.com/wr/featherframe/issues/new). Include the exact error message and your detection source.
