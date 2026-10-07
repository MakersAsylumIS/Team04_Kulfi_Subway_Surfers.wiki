## DAY 5

**Theme:** buttons, the SD card fight, and a steadier Bluetooth link

### Plan
Add physical buttons, and make the pet usable without the laptop.

### What we did
- Tested all six onboard keys with a key-check sketch: all worked, but most of their pins were
  already taken.
- Tried to free two pins by moving the display onto the **SD card's SPI bus**, for an I2C button
  expander.
- Learned what the board's **DIP switches** actually connect (the SD card, a key, the JTAG header).
- Added a third button on **GPIO 12 (MTDI)**, and gave each button one job: **KEY1** power/sleep,
  **KEY3** story (tap pause, double-tap skip, hold replay), **MTDI** volume (tap up, hold down).
- Made the app's Bluetooth pairing **retry and reconnect by itself**.

### What worked
- Three buttons, one job each. Holding KEY1 puts the pet to sleep; pressing it wakes it.
- DIP switches **1 OFF, 2 ON, 3 ON, 4 OFF, 5 OFF**.

### What failed
- **Sharing the SD card's bus with the display broke the SD card**: it wouldn't mount, then mounted
  but couldn't read its own folders. We moved the display back to its own pins.
- Our only expander (a PCA9685) is output-only: no good for buttons.
- No free pin can read a voltage, so no volume knob.
- A button on GPIO 12 wired to ground would stop the board booting (that pin sets the flash voltage
  at power-on); it goes to 3.3 V instead.

### What we learned
- "Free" pins on paper can still cost you a working part in practice.
- Make the device say what's wrong: clear messages like "No SD card answered" saved a lot of time.

### Photos and videos
_Add a photo of the buttons and the DIP switches._
___
