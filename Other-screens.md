Tablets, TRMNLs, and e-readers can show individual detections or the collage. Each one appears in the **Frames** list, and you must [add it](Add-a-frame) before it shows anything.

In the examples below, replace `http://<your-server>` with your Featherframe webapp's address:

- **Featherframe Cloud:** `https://cloud.featherframe.app`. Each screen shows a code until you add it with **Pair a frame**. See [Add a frame](Add-a-frame#featherframe-cloud).
- **Self-hosted:** for example `http://birdnet.local:8181`.

## iPad or Android tablet

Open `http://<your-server>/view` in the browser. It shows the picture in color, full screen, and changes when the frame changes.

**iPad:**
1. Tap **Share**, then **Add to Home Screen**. It then opens without the browser's toolbars.
2. Go to **Settings → Display & Brightness → Auto-Lock**, and choose **Never**.
3. Optional: turn on **Guided Access** to keep the iPad on Featherframe.

**Android:** Use [Fully Kiosk Browser](https://www.fully-kiosk.com) to keep the screen on.

**Boox and other e-ink Android tablets:** Set up as for Android. In the tablet's refresh settings, choose the clearest mode for the browser.

## TRMNL

The 10.3" TRMNL X has the same screen as the EE03 kit, so the picture looks the same. The 7.5" TRMNL OG shows only 4 shades of gray.

1. Hold the button on the back for 5 seconds to open Wi-Fi setup.
2. In the advanced options, set the server to `http://<your-server>`. Don't add a `/` at the end.

A TRMNL checks for a new picture every 15 minutes, and every hour during quiet hours.

## Kobo, Kindle, and KOReader

1. Install TRMNL's app for your device:
   - Kobo: [trmnl-kobo](https://github.com/usetrmnl/trmnl-kobo)
   - Kindle (must be jailbroken): [trmnl-kindle](https://github.com/usetrmnl/trmnl-kindle)
   - KOReader: [trmnl-koreader](https://github.com/usetrmnl/trmnl-koreader)
2. Set its API URL to `http://<your-server>/api`.
3. Set its token to any text.

> [!NOTE]
> These apps don't report the screen size. Set it under **Screen size** on the device's settings in the **Frames** list. Until then, the picture is 1072 × 1448 pixels.

## Any other screen

Self-hosted only.

Any device that can show an image from a URL can show the picture:

```
http://<your-server>/api/view.png?w=1072&h=1448&format=gray256
```

| Parameter | Values |
|---|---|
| `w`, `h` | Width and height in pixels. |
| `format` | `color`, `gray256`, `gray16`, `gray2`, or `mono`. |

A landscape screen shows the picture rotated, so you can hang it in portrait.

## Command line

Self-hosted only.

You can change any frame's settings with `curl`:

```bash
# List frames and their IDs
curl http://<your-server>/api/status | jq '.frames.list[] | {id, title, summary}'

# Name a frame, show the collage, and rotate it
curl -X POST http://<your-server>/api/frames/<ID> \
     -H 'Content-Type: application/json' \
     -d '{"name": "Hall TRMNL", "shows": "collage", "rotation": 270}'

# Remove a frame
curl -X POST http://<your-server>/api/frames/<ID> \
     -H 'Content-Type: application/json' -d '{"forget": true}'
```

Featherframe ignores settings a screen doesn't support. For example, a tablet can't be rotated, and a TRMNL has no mat.

Other addresses for each frame:

- Its current picture: `/api/frames/<ID>/preview.png`
- Its battery readings: `/api/battery?frame=<ID>`
