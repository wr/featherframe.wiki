Your Featherframe webapp has two columns.

- **Left:** a preview of each frame, the status of your detection source, and a history of detections.
- **Right:** your settings.

## Frames

Each screen is one line in the **Frames** list: a kit, a TRMNL, a tablet. Each line shows:

- A status dot: green (checking in on time), amber (late), red (battery almost empty), or gray (not seen yet, or a tablet with its browser page closed).
- The frame's name and what it shows.
- Its battery, Wi-Fi signal, and when it last checked in.

Click a frame to change its settings. Each frame shows only the settings it supports.

| Setting | What it does |
|---|---|
| **Name** | The frame's name. If blank, Featherframe uses the kind of screen. |
| **Content** | **Individual detections**: the most recent species. **Collage**: every species heard today. |
| **Rotation** | Which way up the frame hangs. |
| **Power** | **USB** or **Battery**. Kits only. See [Battery](Battery). |
| **Update interval** | How often the frame checks for a new picture, from 1 minute to 1 day. Kits only. A kit on USB gets new pictures right away, so this shows **Instant**. |
| **Screen size** | Only for screens that don't report their size. |
| **Advanced** | The mat's size and position, a **Mat guide** line to help you set them, and **Reset to defaults**. Kits only. Leave the mat at 0 unless your frame has a paper mat over the screen. |
| **Details** | Information the frame reports: IP address, firmware, screen, board, and ID. |

When a new screen asks to connect, it appears at the top of the list with **Add** and **Ignore**. Ignored screens move to the bottom of the list.

## Household settings

These settings apply to every frame.

- **Detection source**: BirdWeather, BirdNET-Pi, BirdNET-Go, or a local database. See [Detection sources](Detection-sources). To hide species, open **Blocked species** and enter one name per line. Set the confidence threshold in your detector, not here.
- **Image generation**: optional. See [AI illustrations](AI-illustrations).
- **Individual detections**:
  - **Region**: which book of illustrations to use first: Audubon's North America, or Gould's Europe, Australia or Asia. The other books fill in species the first one doesn't have.
  - Whether to generate an AI illustration for species that have none.
- **Collage**:
  - How often it's rebuilt during the day.
  - The most species it shows. Leave blank for no limit.
  - Whether to generate it with AI.
  - **Quiet hours**: 22:00–06:00, or sunset to sunrise. During quiet hours, every frame shows the day's collage.
- **Generated illustrations**: every AI illustration, with backup and restore.
- **General settings**: your email, the webapp's password, and automatic firmware updates.
