## DAY 2

**Theme:** figuring things out · hardware testing, day 2 of 3

### Plan
Get sound out of the board, and prove Bluetooth works.

### What we did
- Uploads now worked, but the board **hung before `setup()`**: the log stopped at
  `entry 0x400805b4`. PSRAM was enabled on the "ESP32 Dev Module" profile; switching to
  **ESP32 Wrover Module** fixed it.
- Spent most of the day on **silence**. The audio library logged healthy data flowing, and nothing
  came out. Two separate causes, identical symptoms: the example used the **V2** board variant (ours
  is **V1**), and it **never set the volume**. Both fixes together gave us our first tone.
- Wrote a **Bluetooth test** sketch and checked it with **nRF Connect** on a phone before involving
  the browser: play commands, playback updates, pat and double-pat all worked.
- Connected the **speaker** to ROUT and tested volumes.
- **Decided:** the pet plays the stories from its own SD card (not the phone), and we build a
  **web app** rather than a native one (our only phone was an iPhone, our laptop a Windows Surface).

### What worked
- Bluetooth, first time, once tested on its own.
- The speaker at **volume 0.9** (0 dB on this codec).

### What failed
- Volume 0.7 was too quiet (about −10 dB) and 1.0 distorted (+4.5 dB).
- A Bluetooth-speaker sketch was too big to upload until we chose the **Huge APP** partition.

### What we learned
- Change one thing at a time: changing the board profile and a library setting together cost us
  hours.
- Write down the working configuration the moment it works (`AudioKitEs8388V1` + `setVolume()`).

### Photos and videos
_Add a clip of the first tone and the Bluetooth test on nRF Connect._
___
