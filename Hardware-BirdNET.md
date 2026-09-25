What you need to hear the birds. New to BirdNET? Read [About BirdNET](About-BirdNET) first.

## The short answer

- **Easiest:** buy a [BirdWeather PUC](https://www.birdweather.com/shop-birdweather-puc). Plug it in outside, and use the [hosted](Install-the-server#hosted) Featherframe server.
- **DIY:** a Raspberry Pi 5, a USB microphone, and [BirdNET-Go](https://github.com/tphakala/birdnet-go). Run Featherframe on the same Pi.

## Off the shelf

| | What it is | With Featherframe |
|---|---|---|
| **[BirdWeather PUC](https://www.birdweather.com/shop-birdweather-puc)** | A weatherproof listening station from Scribe Labs. Two mics, Wi-Fi, BirdNET built in. No computer needed. | Through [BirdWeather](Detection-sources#birdweather) |
| **[Haikubox](https://haikubox.com)** | A backyard listening box, built with the Cornell BirdNET team. | ❌ Not supported yet |

Don't have a station at all? You can use any public station on [BirdWeather](https://app.birdweather.com), like one near you.

## Build your own

### The computer

| Computer | BirdNET-Pi | BirdNET-Go |
|---|---|---|
| **Raspberry Pi 5** (2 GB+) | ✅ | ✅ Recommended |
| Raspberry Pi 4B (4 GB) | ✅ | ✅ |
| Raspberry Pi 3B+, Zero 2 W | ✅ (64-bit Lite OS) | ❌ |
| Linux PC, NUC, or NAS (Docker) | ❌ | ✅ |
| Mac or Windows | ❌ | ✅ (binary, not Docker) |

- Use a **64-bit** OS.
- Use a **high-endurance** microSD card, 64 GB or more. Recording all day wears out ordinary cards.
- Wired Ethernet is more reliable than Wi-Fi, if a cable can reach.

Featherframe can run on the same computer. See [Install the server](Install-the-server#on-your-birdnet-device).

### The microphone

The mic matters more than the computer.

| Mic | Why |
|---|---|
| **[Boya BY-LM40](https://www.boyamic.com/)** | Cheap, plug-and-play USB. A good first mic, but not very sensitive. |
| **Clippy EM272** from [Micbooster](https://micbooster.com) + a USB sound card | The community favorite. Much more sensitive. Needs a cheap mono USB sound card. |
| **[RØDE AI-Micro](https://rode.com/en/interfaces-and-mixers/ai-micro)** + a lavalier mic | A better USB sound card, if you want to step up. |

More: [BirdNET-Pi's microphone guide](https://github.com/mcguirepr89/BirdNET-Pi/wiki/Microphones-and-USB-audio-sound-cards-for-BirdNET-Pi) (a work in progress) and [BirdNET-Go's hardware page](https://github.com/tphakala/birdnet-go/wiki/hardware).

### Outside

- 🏠 Put the mic **under an eave**, not sealed in plastic. A sealed mic hears less.
- 🌬️ Add a foam windscreen or a furry "dead cat" to cut wind noise.
- 📦 Keep the computer in its own weatherproof box, or indoors with the mic cable run outside.
- 🔇 Point it away from roads, AC units, and pool pumps.

There's no single right build. See how others did theirs in [BirdNET-Pi's discussions](https://github.com/mcguirepr89/BirdNET-Pi/discussions/781).

## Next

Set up [BirdNET-Pi](https://github.com/Nachtzuster/BirdNET-Pi) or [BirdNET-Go](https://github.com/tphakala/birdnet-go), then follow the [Quickstart](Quickstart).
