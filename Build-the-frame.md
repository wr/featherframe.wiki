## Parts

- A compatible e-ink panel
   - **[Seeed XIAO ePaper DIY Kit EE03](https://www.seeedstudio.com/XIAO-ePaper-DIY-Kit-EE03-for-10-3-Monochrome-ePaper-Display.html?sensecap_affiliate=aVzGKGh)**: a 10.3" grayscale screen with very fast refresh times.
   - **[Seeed XIAO ePaper DIY Kit EE02](https://www.seeedstudio.com/XIAO-ePaper-DIY-Kit-EE02-for-13-3-Spectratm-6-E-Ink.html?sensecap_affiliate=aVzGKGh)**: a 13.3" Spectra 6 screen. Beautiful, but takes about 25 seconds to refresh.
- **[A photo frame](https://amzn.to/3V1nJFo)**: I really like this one from Homeforia.
- **A USB-C power supply** to power the frame. You can also power it from a [battery](Battery).

## Assemble

[[TODO: Add link to youtube build video]]

1. Attach the XIAO board to the driver board.
2. Connect the screen's ribbon cable to the driver board, and close the latch.
3. Put it in the frame in portrait orientation. Leave the buttons where you can reach them.

## Buttons

The XIAO boards come with four buttons, shown in order below:

|   |   |
| --- | --- |
| **USB-C**| Power input and [USB firmware flashing](Flash-the-frame) |
| **KEY0** | Check for a new picture |
| **KEY1** | Show today's collage |
| **KEY2** | Show the frame's status<br>**Hold 3 seconds:** change Wi-Fi.<br>**Hold while turning on:** erase all settings, including Wi-Fi |
| **KEY3** | Reset the frame |
| **Switch** | Power on/off when on battery power only |

## Status light (optional)

You can add a small colour light behind the mat that shows what the frame is doing. It needs one addressable RGB pixel, such as a [WS2812B on a small board](https://www.amazon.com/dp/B01D1FFVOA), three short wires, and a soldering iron. It works on both kits.

1. Find **U6** on the driver board: an empty footprint with eight pads, just below the XIAO. The chip next to it, **U5**, is fitted; leave it alone.
2. Before soldering, check the pads with a multimeter in continuity mode:
   - Pads 7 and 8 beep to the XIAO's **3V3** pin.
   - Pad 4 beeps to the XIAO's **GND** pin.
   - Pad 1 is next to the empty spot for **R39**, on the same row as pad 4.
3. Solder the light's wires:

   | Light | U6 pad |
   | --- | --- |
   | **DIN** | 1 |
   | **5V** | 7 or 8 (3.3 V) |
   | **GND** | 4 |

4. Leave the light's **DOUT** side unconnected.
5. Mount the light behind a small hole in the mat.

The light needs firmware 0.2.8 or newer. It is dark while the frame shows pictures normally:

| Light | Meaning |
| --- | --- |
| White, breathing | Starting up or restarting |
| Blue, breathing | Wi-Fi setup is open |
| Amber, breathing | Waiting to be added in your Featherframe webapp |
| Purple, fast breathing | Installing a firmware update |
| Red, blinking | Can't join Wi-Fi |
| Orange, blinking | On Wi-Fi, but can't reach the server |
| Green for 3 seconds | Connected |

> [!NOTE]
> On battery, the light stays dark between check-ins. The light draws about 1 mA even when dark, which shortens battery life a little.

Next: [Flash the frame](Flash-the-frame).
