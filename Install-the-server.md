The server gets detections from your BirdNET device (or other source), builds the images, and sends them to your frame. It also serves the Featherframe web dashboard, where you can change settings.

You can use the hosted server, or install it on the computer that runs BirdNET.

## Hosted
If you don't own a BirdNET device and/or don't want to host the Featherframe webapp locally, you can use our cloud-hosted option.

1. Sign up at [featherframe.app](https://featherframe.app).
2. Choose your detection source:
   - **BirdWeather** (default): enter your station URL or ID.
   - **BirdNET-Go**: [[STUB: link to instructions for setting up birdnet-go webhook]]
   - **BirdNET-Pi**: [[STUB: link to instructions for setting up birdnet-pi apprise]]
3. [Flash](Flash-the-frame) and [add](Add-a-frame) your frame.

## On your BirdNET device
You can install the Featherframe webapp alongside [BirdNET-Pi](https://github.com/Nachtzuster/BirdNET-Pi) or [BirdNET-Go](https://github.com/tphakala/birdnet-go) on a Raspberry Pi or home server.

### BirdNET-Pi or BirdNET-Go

SSH into your BirdNET device, then run these three commands:

```bash
git clone https://github.com/wr/featherframe ~/featherframe
cd ~/featherframe/server
./install.sh
```
[[STUB: let's unjankify this, and instruct users to set up Apprise(pi) and Webhook(go) notifications instead. we'll need to update the webadmin software too]] 

BirdNET-Go and Featherframe both use port 8080 by default, so `--port 8081` moves Featherframe to 8081. [[STUB: let's just have featherframe NOT use 8080 by default. 8181 or something]]

You can also install Featherframe on a different computer on your network, like a NAS. [[STUB: we should offer docker-compose]]

### When it finishes

The installer prints the address of your Featherframe page, for example `http://birdnet.local:8181/`. Open it and check the detection source. It shows the time of the last detection. If it can't connect, see [Troubleshooting](Troubleshooting#detection-sources).

### What the installer does

- Installs Featherframe and its Python packages.
- Downloads the Audubon plates Featherframe uses (about 2.9 GB). [[STUB: verify this is still correct filesize]]
- Starts Featherframe now and each time the computer starts, at low priority so BirdNET runs first.

### Installer options [[STUB: check if any of this is still right, or necessary.]]

| Option | What it does |
|---|---|
| `--port 9000` | Uses port 9000 instead of 8080. |
| `--source birdnet-pi` or `--source birdnet-go --url …` | Sets the detection source. |
| `--skip-plates` | Doesn't download plates. |
| `--all-plates` | Downloads all 435 of Audubon's plates, not only the ones Featherframe uses. |
| `--no-service` | Doesn't start Featherframe automatically. |
| `--check` | Lists what the installer would change, and changes nothing. |

### Update

```bash
cd ~/featherframe && git pull && cd server && ./install.sh
```

This keeps your settings, frames, AI plates, and port. It downloads only the new plates it needs, then restarts Featherframe.

### Back up your AI plates

AI plates are stored only on this computer, and each one cost money to make. Before you move or reinstall the server:

1. On your Featherframe page, go to **Generated plates on file**.
2. Click **Download a backup**.

To restore them, click **Restore from a backup** on the new server. It doesn't replace a plate that is newer than the one in the backup.

### Add a password

The Featherframe page has no password by default. Use it only on your home network. Don't make it reachable from the internet.

To add a password, go to **General settings** and turn on **Require a password**. You'll then sign in with your email and password. Frames don't need the password.

If you forget the password, run this command, then restart Featherframe:

```bash
~/featherframe/server/.venv/bin/python -m featherframe --clear-password
```

If you changed Featherframe's data folder, run the command with the same `FEATHERFRAME_*` settings as the service.
