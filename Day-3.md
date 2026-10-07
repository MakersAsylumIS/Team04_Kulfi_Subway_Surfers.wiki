## DAY 3

**Theme:** hardware testing, day 3 of 3 · the screen and the SD card

### Plan
Get the display working, then play a story from the SD card.

### What we did
- Brought up the **2.4" TFT**. The product page said ILI9341; it only works with the **ST7789**
  driver, which is what the group's face code already used.
- Showed the phone's GPS position on the pet's screen over Bluetooth, as a test of display and
  Bluetooth together.
- Tried a small **OLED** as a test screen as well, on the board's second I2C bus.
- Converted story recordings for the pet and played the first **WAV from the SD card**.
- Started on the web app's minimum: real GPS, the Start journey tap (which unlocks audio), the map.

### What worked
- The TFT, once DC moved off GPIO 19 (to 21 first, later 22).
- WAVs made with **ffmpeg** (16-bit, mono, 22050 Hz) played straight away.

### What failed
- The screen stayed **black with DC on GPIO 19**: that pin is wired to one of the board's keys.
- The OLED stayed black: the library's second-I2C mode is compiled out on the ESP32. We wrote a
  small driver for it.
- A WAV exported from **FL Studio** played for one bar: it was 24-bit, with extra chunks before the
  audio. The firmware now reads the file properly and says exactly what's wrong.
- The TFT sometimes went **white**; slowing its SPI to 20 MHz and re-initialising it per story fixed it.

### What we learned
- Trust working code over a product listing.
- Bring up one part at a time with a tiny sketch for each; when they're combined, every failure
  points at one new thing.

### Photos and videos
_Add photos of the screen's first frames and the wiring._
___
