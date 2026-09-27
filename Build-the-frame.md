## Parts

- A compatible e-ink panel
   - **[Seeed XIAO ePaper DIY Kit EE03](https://www.seeedstudio.com/XIAO-ePaper-DIY-Kit-EE03-for-10-3-Monochrome-ePaper-Display.html?sensecap_affiliate=aVzGKGh)**: a 10.3" grayscale screen with very fast refresh times.
   - **[Seeed XIAO ePaper DIY Kit EE02](https://www.seeedstudio.com/XIAO-ePaper-DIY-Kit-EE02-for-13-3-Spectratm-6-E-Ink.html?sensecap_affiliate=aVzGKGh)**: a 13.3" Spectra 6 screen. Beautiful, but takes about 15 seconds to refresh.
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

## Status LED (optional)

You can add a small colour LED behind the mat that shows what the frame is doing. See [Status LED](Status-LED).

Next: [Flash the frame](Flash-the-frame).
