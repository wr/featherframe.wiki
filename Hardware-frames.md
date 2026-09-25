What to put on the wall. You need one screen per frame, and you can have as many frames as you like.

## The short answer

Get the **EE03 kit**, a frame, and a USB-C power supply. Or buy one ready-made from [Wells Workshop](https://shop.wells.ee).

## The kits

Featherframe's firmware runs on two kits from Seeed Studio. Each is an e-paper screen, a driver board, and a XIAO ESP32-S3 Plus.

| | **[EE03](https://www.seeedstudio.com/XIAO-ePaper-DIY-Kit-EE03-for-10-3-Monochrome-ePaper-Display.html?sensecap_affiliate=aVzGKGh)** | **[EE02](https://www.seeedstudio.com/XIAO-ePaper-DIY-Kit-EE02-for-13-3-Spectratm-6-E-Ink.html?sensecap_affiliate=aVzGKGh)** |
|---|---|---|
| Screen | 10.3" | 13.3" |
| Pixels | 1404 × 1872 | 1200 × 1600 |
| Tones | 16 shades of gray | Six inks: black, white, red, yellow, blue, green |
| Picture change | About 2 seconds | About 30 seconds, with a lot of flashing |
| Looks like | A crisp engraving | A hand-colored print |
| Shows by default | Each new species | The day's collage |
| Best for | Most people | A big color print you don't mind changing slowly |

Both are portrait, 3:4, and look like paper: no glow, readable in sunlight, and no power used to keep a picture up.

**Which one?** The EE03 changes quickly and quietly, so it keeps up with every new species. The EE02's 30-second change is slow enough that it's better on the collage, which changes a few times a day.

## The frame

- **[A photo frame](https://amzn.to/3V1nJFo)**: I really like this one from Homeforia.
- Any frame deep enough for the driver board works. Leave the buttons where you can reach them.
- A paper mat over the screen looks great. Set the mat's size under the frame's **Advanced** settings so the picture lines up with it. See [Settings](Settings).

## Power

- **USB-C** (recommended): any phone charger. New pictures show up right away.
- **Battery**: a protected single-cell (1S) LiPo with a JST-PH connector. A 2000 mAh cell lasts weeks to months. See [Battery](Battery).

## Already have a screen?

You don't need a kit. These show the same pictures:

| Screen | Notes |
|---|---|
| **TRMNL X** | Same 10.3" screen as the EE03. Looks identical. |
| **TRMNL OG** | 7.5", 4 shades of gray. |
| **Kobo, Kindle, KOReader** | Through TRMNL's apps. Kindles must be jailbroken. |
| **iPad, Android tablet, Boox** | Open a web page. Color on a tablet. |

Setup for each is on [Other screens](Other-screens).

## Something else?

Any e-paper screen with 16 shades of gray or Spectra 6 color can be ported. The server already renders for any size. See [Porting to another panel](Porting-to-another-panel).

## Next

[Build the frame](Build-the-frame) → [Flash the frame](Flash-the-frame) → [Add a frame](Add-a-frame)
