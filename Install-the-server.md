The server gets detections from your BirdNET device or BirdWeather station, draws the pictures, and sends them to your frames. It also runs the Featherframe webapp, where you add frames and change settings.

You can use the hosted server, or install it on your BirdNET device.

## Hosted

If you don't have a BirdNET device, or don't want to run Featherframe yourself, use the hosted server.

1. Sign up at [featherframe.app](https://featherframe.app).
2. In the Featherframe webapp, go to **Detection source** and [connect your source](Detection-sources).
3. [Flash](Flash-the-frame) and [add](Add-a-frame) your frame.

## On your BirdNET device

You can install the Featherframe webapp alongside [BirdNET-Pi](https://github.com/Nachtzuster/BirdNET-Pi) or [BirdNET-Go](https://github.com/tphakala/birdnet-go) on a Raspberry Pi or home server.

1. SSH into your BirdNET device, then run:

   ```bash
   git clone https://github.com/wr/featherframe ~/featherframe
   cd ~/featherframe/server
   ./install.sh
   ```

2. When it finishes, the installer prints the address of your Featherframe webapp, for example `http://birdnet.local:8181`. Open it.
3. Go to **Detection source** and [connect your source](Detection-sources).
4. [Flash](Flash-the-frame) and [add](Add-a-frame) your frame.

Featherframe uses port 8181, so it doesn't clash with BirdNET-Go on 8080.

### What the installer does

- Installs Featherframe and its Python packages.
- Downloads the Audubon illustrations Featherframe uses (about 2.7 GB).
- Starts Featherframe now and each time the device starts, at low priority so BirdNET runs first.

### Installer options

| Option | What it does |
|---|---|
| `--port 9000` | Uses port 9000 instead of 8181. |
| `--skip-plates` | Doesn't download Audubon's illustrations. Run `./install.sh` again later to download them. |
| `--all-plates` | Downloads all 435 of Audubon's illustrations (about 2.9 GB), not only the ones Featherframe uses. |
| `--no-service` | Doesn't start Featherframe automatically. |
| `--check` | Lists what the installer would change, and changes nothing. |

### Update

```bash
cd ~/featherframe && git pull && cd server && ./install.sh
```

This keeps your settings, frames, AI illustrations, and port. It downloads only the new illustrations it needs, then restarts Featherframe.

### Back up your AI illustrations

AI illustrations are stored only on your BirdNET device, and each one cost money to make. Before you move or reinstall the server:

1. In the Featherframe webapp, go to **Generated illustrations**.
2. Click **Download a backup**.

To restore them, click **Restore from a backup** on the new server. It doesn't replace an illustration that is newer than the one in the backup.

### Add a password

The Featherframe webapp has no password by default. Use it only on your home network. Don't make it reachable from the internet.

To add a password, go to **General settings** and turn on **Require a password**. You'll then sign in with your email and password. Frames don't need the password.

If you forget the password, run this command, then restart Featherframe:

```bash
~/featherframe/server/.venv/bin/python -m featherframe --clear-password
```

If you changed Featherframe's data folder, run the command with the same `FEATHERFRAME_*` settings as the service.
