## 📋 Bill of Materials (BoM)

The BoM file: [BOM.csv](https://github.com/MakersAsylumIS/Team04_Kulfi_Subway_Surfers/blob/main/BOM.csv)
(columns: Name of the Material/Component, Quantity, Reference Link, Additional Note).

### The pet

| Component | Qty | Note |
|---|---|---|
| Ai-Thinker **ESP32-A1S Audio Kit v2.2** (ES8388 codec) | 1 | The main board: ESP32 with 4 MB flash and 4 MB PSRAM, Bluetooth LE, audio codec, speaker amp, headphone jack, microSD slot, USB. Bought from Probots (₹2,499). Several look-alike revisions exist: check with an I2C scan (ours: codec at 0x10). |
| **2.4" 240×320 SPI colour TFT** (ST7789 driver) | 1 | The pet's screen. Sold as ILI9341; works with the ST7789 driver. On its own SPI bus. |
| **Speaker**, 4 Ω 3 W | 1 | On the board's ROUT terminals |
| **microSD card** | 1 | FAT32; holds `stories/` (WAV) and `media/` (videos) |
| **Tactile push button** | 1 | Volume, on MTDI (GPIO 12) to 3.3 V. Two more can go across the onboard KEY1 and KEY3. |
| **Li-ion battery**, 3.7 V 950 mAh (3-pin connector) | 1 | Not wired yet |
| **Slide switch** | 1 | Planned, on the battery's + wire, for a real off |
| **Jumper wires** (female–female) | 12 | Display and button |
| **USB data cable** (micro-USB) | 1 | Must carry data, not charge only: our first blocker |
| **3D-printed enclosure**: base and front | 1 set | [CAD files](Circuit-&-CAD-Files#-cad-files) |

### Optional / used for testing

| Component | Qty | Note |
|---|---|---|
| 1.3" SH1106 128×64 I2C OLED | 1 | Early test screen, used instead of the TFT |

### What changed from the original BoM

Our first list was 27 lines. The **NEO-6M GPS** came out (the phone's assisted GPS works inside a
train carriage where a bare module barely gets a fix), and so did the **PN532 NFC** (pet-to-pet
runs on Bluetooth, which the ESP32 already has). Buying the A1S Audio Kit made a separate amplifier,
microphone, SD module and buttons redundant: the kit has them on board. More in the
[engineering log](https://github.com/MakersAsylumIS/Team04_Kulfi_Subway_Surfers/blob/main/Documentation/ENGINEERING-LOG.md#parts-list-what-changed-and-why).
