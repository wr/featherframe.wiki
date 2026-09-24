The server gets detections from your detector, draws the plates, and sends them to your frames. It also serves the Featherframe page, where you change settings.

You can use the hosted server, or install it on the computer that runs BirdNET.

## Hosted

1. Join the waitlist at [featherframe.app](https://featherframe.app). You'll get an invitation by email.
2. Sign in, and choose your detection source:
   - **BirdWeather** (default): enter your station URL or ID.
   - **BirdNET-Go**: enter its URL. It must be reachable from the internet.
   - **BirdNET-Pi**: set BirdNET-Pi's notifications to send to the address the page shows.
3. [Flash](Flash-the-frame) and [add](Add-a-frame) your frame.

## On your BirdNET computer

### BirdNET-Pi

```bash
git clone https://github.com/wr/featherframe ~/featherframe
cd ~/featherframe/server
./install.sh
```

### BirdNET-Go

```bash
git clone https://github.com/wr/featherframe ~/featherframe
cd ~/featherframe/server
./install.sh --source birdnet-go --url http://localhost:8080 --port 8081
```

BirdNET-Go and Featherframe both use port 8080 by default, so `--port 8081` moves Featherframe to 8081.

You can also install Featherframe on a different computer on your network, like a NAS. Replace `localhost` with the address of the computer that runs BirdNET-Go.

### When it finishes

The installer prints the address of your Featherframe page, for example `http://birdnet.local:8080/`. Open it and check the detection source. It shows the time of the last detection. If it can't connect, see [Troubleshooting](Troubleshooting#detection-sources).

### What the installer does

- Installs Featherframe and its Python packages.
- Downloads the Audubon plates Featherframe uses (about 2.9 GB).
- Starts Featherframe now and each time the computer starts, at low priority so BirdNET runs first.

### Installer options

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
