Your Featherframe page has two columns.

- **Left:** a preview of each frame, the status of your detection source, and a history of detections.
- **Right:** your settings.

## Frames

Each screen is one line in the **Frames** list: a kit, a TRMNL, a tablet. Each line shows:

- A status dot: green (checking in on time), amber (late), red (battery almost empty), or gray (not seen yet, or a tablet with the page closed).
- The frame's name and what it shows.
- Its battery, Wi-Fi signal, and when it last checked in.

Click a frame to change its settings. Each frame shows only the settings it supports.

| Setting | What it does |
|---|---|
| **Name** | The frame's name. If blank, Featherframe uses the kind of screen. |
| **Content** | **Individual detections**: the most recent species. **Collage**: every species heard today. |
| **Rotation** | Which way up the frame hangs. |
| **Power** | **USB** or **Battery**. Kits only. See [Battery](Battery). |
| **Update interval** | How often the frame checks for a new plate, from 1 minute to 1 day. Kits only. A kit on USB gets new plates right away, so this shows **Instant**. |
| **Screen size** | Only for screens that don't report their size. |
| **Advanced** | The mat's size and position, a **Mat guide** line to help you set them, and **Reset to defaults**. Kits only. Leave the mat at 0 unless your frame has a paper mat over the screen. |
| **Details** | Information the frame reports: IP address, firmware, screen, board, and ID. |

When a new screen asks to connect, it appears at the top of the list with **Add** and **Ignore**. Ignored screens move to the bottom of the list.

## Household settings

These settings apply to every frame.

- **Detection source**: BirdNET-Pi, BirdNET-Go, BirdWeather, or BirdNET-Pi notifications (Apprise). Click **Test connection** to check it. To hide species, open **Advanced** and enter one name per line. Set the confidence threshold in your detector, not here.
- **Image generation**: optional. See [AI plates](AI-plates).
- **Individual detections**:
  - **Region**: which book of plates to use first. Only Audubon's North America is available now.
  - Whether to draw an AI plate for species that have no plate.
- **Collage**:
  - How often it's redrawn during the day.
  - The most species it shows. Leave blank for no limit.
  - Whether to draw it with AI.
  - **Quiet hours**: 22:00–06:00, or sunset to sunrise. During quiet hours, every frame shows the day's collage.
- **Generated plates on file**: every AI plate, with backup and restore.
- **General settings**: your email, the page password, and automatic firmware updates.
