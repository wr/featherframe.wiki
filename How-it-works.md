```
 BirdNET-Pi, BirdNET-Go   ──▶  Featherframe server  ──▶  Frame (ESP32-S3)  ──▶  E-paper screen
 or BirdWeather                (FastAPI)                 GET /api/frame
```

The repository has two parts:

- **`server/`**: a Python (FastAPI) service. It reads detections, chooses illustrations, renders a picture for each frame's screen, and runs the Featherframe webapp. All the logic is here.
- **`firmware/`**: an ESP32-S3 program. It downloads its picture from the server and shows it. It makes no decisions.

## Server

- It only reads from your detector. It never writes to or locks BirdNET's database.
- It renders a new picture only when a detection qualifies. By default it does nothing, to keep screen changes few.
- It renders pictures in the background. A web request only sends a picture that's already rendered.

There are two pictures: **individual detections** (one species at a time) and **collage**. Each is composed once, then fitted, matted, dithered, and packed for each frame that shows it.

## Firmware

- **On USB:** the frame keeps a WebSocket open to the server. The server tells it as soon as its picture changes.
- **On battery:** the frame wakes on a timer or a button press. It sends the ETag of its current picture. The server answers `304` if nothing changed, or sends the new picture.

The picture format (FFF) is a 16-byte header followed by 4-bit pixels. For the EE03 kit it's 1872 × 1404 landscape, rotated by the server.

## More

[`AGENTS.md`](https://github.com/wr/featherframe/blob/main/AGENTS.md) describes the architecture in detail, for contributors and coding agents.
