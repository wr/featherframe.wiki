An optional LED behind the mat shows what the frame is doing. It needs one addressable RGB pixel, such as a [WS2812B on a small board](https://www.amazon.com/dp/B01D1FFVOA), three short wires, and a soldering iron. It works on both kits, with firmware 0.2.8 or newer.

## Wiring

1. Find **U6** on the driver board: an empty footprint with eight pads, just below the XIAO. The chip next to it, **U5**, is fitted; leave it alone.
2. Before soldering, check the pads with a multimeter in continuity mode:
   - Pads 7 and 8 beep to the XIAO's **3V3** pin.
   - Pad 4 beeps to the XIAO's **GND** pin.
   - Pad 1 is next to the empty spot for **R39**, on the same row as pad 4.
3. Solder the LED's wires:

   | LED | U6 pad |
   | --- | --- |
   | **DIN** | 1 |
   | **5V** | 7 or 8 (3.3 V) |
   | **GND** | 4 |

4. Leave the LED's **DOUT** side unconnected.
5. Mount the LED behind a small hole in the mat.

## Colors

The LED is dark while the frame shows pictures normally.

| Color | Meaning |
| --- | --- |
| White, breathing | Starting up or restarting |
| Blue, breathing | Wi-Fi setup is open |
| Amber, breathing | Waiting to be added in your Featherframe webapp |
| Purple, fast breathing | Installing a firmware update |
| Red, blinking | Can't join Wi-Fi |
| Orange, blinking | On Wi-Fi, but can't reach the server |
| Green for 3 seconds | Connected |

> [!NOTE]
> On battery, the LED stays dark between check-ins. The LED draws about 1 mA even when dark, which shortens battery life a little.

Next: [Flash the frame](Flash-the-frame).
