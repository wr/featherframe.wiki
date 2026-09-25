From nothing to a bird on your wall. About 30 minutes.

## You need

- ✅ A bird detector: [BirdNET-Pi](https://github.com/Nachtzuster/BirdNET-Pi), [BirdNET-Go](https://github.com/tphakala/birdnet-go), or a [BirdWeather](https://www.birdweather.com) station. No detector yet? See [BirdNET hardware](Hardware-BirdNET).
- ✅ A screen: an [EE03 or EE02 kit](Hardware-frames), or a [TRMNL, e-reader, or tablet](Other-screens).
- ✅ A USB-C cable, and Chrome or Edge on a computer.

## 1. Get a server

Pick **one**.

**☁️ Hosted** (nothing to install)

- Join the waitlist at [featherframe.app](https://featherframe.app).
- Open the invitation email. Done.

**🍓 On your BirdNET device**

- SSH in, then paste:

  ```bash
  git clone https://github.com/wr/featherframe ~/featherframe && cd ~/featherframe/server && ./install.sh
  ```

- Open the address it prints, like `http://birdnet.local:8181`.

**🐳 On a NAS (Docker)**

- Download [docker-compose.yml](https://github.com/wr/featherframe/blob/main/docker-compose.yml). Set `TZ` in it.
- Run:

  ```bash
  docker compose up -d
  ```

- Open `http://<your-server>:8181`.

## 2. Connect your detector

- In the webapp, open **Detection source**.
- Pick yours. Follow its steps on [Detection sources](Detection-sources).
- ✔️ You should see detections arrive.

## 3. Flash the frame

- Plug the frame into your computer.
- In the webapp: **Frames** → **⋯** → **USB firmware update**.
- Click **Connect**, pick the frame, click **Install**.
- Enter your Wi-Fi.

Bought a pre-flashed frame? Skip this. Hold **KEY2** for 3 seconds and join **Featherframe-Setup** from your phone to give it Wi-Fi.

## 4. Add the frame

- **Hosted:** the frame shows a six-letter code. **Frames** → **⋯** → **Pair a frame** → type it.
- **Your own server:** click **Add** at the top of **Frames**.

## 5. Hang it

- Put it in the frame, portrait.
- Plug in USB-C.
- 🐦 The next bird your detector hears shows up.

Don't want to wait? Under the preview, open **Tools** → **Manual override**, type `Northern Cardinal`, click **Show**.

## Stuck?

- Frame not showing up → [Troubleshooting](Troubleshooting#the-frame-doesnt-check-in)
- No detections → [Troubleshooting](Troubleshooting#detection-sources)
- More detail on any step → [Install the server](Install-the-server), [Flash the frame](Flash-the-frame), [Add a frame](Add-a-frame)
