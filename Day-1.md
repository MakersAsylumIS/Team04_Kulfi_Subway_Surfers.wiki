## DAY 1

**Theme:** figuring things out · hardware testing, day 1 of 3

### Plan
Unpack the parts, get the ESP32 board talking to the laptop, and make a first sound.

### What we did
- Took stock of what we had against the parts list: the **ESP32-A1S Audio Kit**, a 2.4" TFT, a
  speaker, an SD card, buttons, a Li-ion cell.
- Tried to upload a first sketch. **No COM port appeared at all**, though the board's LED was on.
- Worked out what the board actually is. There are at least four boards sold as "ESP32 Audio Kit",
  with different codecs and pin maps, and online pinouts disagree. An **I2C scan** answered at
  `0x10` on SDA 33 / SCL 32: an **ES8388** codec. Everything else follows from that.
- Talked through the big decisions: what the pet is for, and whether to build a native app or a
  web app.

### What worked
- The I2C scan: one sketch told us exactly which board we had.

### What failed
- **The USB cable was charge-only.** It powered the board but carried no data. A cable that had
  synced a phone fixed it.
- Then Windows showed the board under *Other devices* (Code 28): the **CP210x driver** was missing.

### What we learned
- Identify the exact board before trusting any pinout you find online.
- "No COM port" is almost always the cable or the driver, not the board.

### Photos and videos
_Add photos of the parts laid out and the first upload._
___
