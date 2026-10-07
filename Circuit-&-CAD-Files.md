## 🔗 Block and Circuit Diagram

### Circuit

![The pet: circuit](https://github.com/MakersAsylumIS/Team04_Kulfi_Subway_Surfers/raw/main/Electronics/pet-circuit.png)

Files in the repo: [pet-circuit.svg](https://github.com/MakersAsylumIS/Team04_Kulfi_Subway_Surfers/blob/main/Electronics/pet-circuit.svg)
(editable) and [pet-circuit.png](https://github.com/MakersAsylumIS/Team04_Kulfi_Subway_Surfers/blob/main/Electronics/pet-circuit.png).
Drawn by hand as an SVG rather than in CirkitDesigner, since the pet is one off-the-shelf board
with a few parts wired to its headers. Every wire, the DIP switches and the pin budget:
[Electronics](https://github.com/MakersAsylumIS/Team04_Kulfi_Subway_Surfers/tree/main/Electronics).

### System architecture

```mermaid
flowchart LR
  GPS[Phone location<br/>or a simulated ride] --> T[Trigger rules<br/>nearest story in range,<br/>two fixes, once per journey]
  T --> P{Pet paired?}
  P -- no --> Phone[Story plays on the phone]
  P -- yes --> BLE[Bluetooth LE:<br/>play story id]
  BLE --> Pet[Pet plays the WAV<br/>from its SD card,<br/>shows place + progress]
  Pet -- buttons, playback --> Phone
```

### Wiring at a glance

| Display pin | Board pin | | Other part | Board pin |
|---|---|---|---|---|
| VCC, LED | 3.3 V | | Speaker + / − | ROUT + / − |
| GND | GND | | Volume button | MTDI (IO12) ↔ 3.3 V |
| SCK | IO18 | | Power key | KEY1 (IO36), onboard |
| SDI | IO23 | | Story key | KEY3 (IO19), onboard |
| CS | IO5 | | SD card | onboard slot; DIP 1 OFF, 2 ON, 3 ON, 4 OFF, 5 OFF |
| DC | IO22 | | Battery (planned) | BAT, through a slide switch |
| RESET | EN | | Laptop | micro-USB |

---

## 🧩 CAD Files

The pet's enclosure: a two-part shell, 3D printed on day 6 over three iterations.

**Built on:** [ESP32 D1 Mini Snap-Together Case](https://www.printables.com/model/84791-esp32-d1-mini-snap-together-case) by [bkgoodman](https://www.printables.com/@bkgoodman_108348) on Printables,
licensed [CC BY-NC](https://creativecommons.org/licenses/by-nc/4.0/). We adapted its snap-together design to fit our board, screen and
speaker, so our enclosure files are shared under the same terms (attribution, non-commercial).

The latest versions:

| File | Part | Outline (as modelled) |
|---|---|---|
| [`/CAD/base_v2.stl`](https://github.com/MakersAsylumIS/Team04_Kulfi_Subway_Surfers/blob/main/CAD/base_v2.stl) | Base | 89.7 × 83.7 × 23.2 |
| [`/CAD/front_v3.stl`](https://github.com/MakersAsylumIS/Team04_Kulfi_Subway_Surfers/blob/main/CAD/front_v3.stl) | Front | 89.7 × 83.7 × 28.1 |

GitHub shows a 3D preview of each STL. **To add:** the source CAD files (Fusion 360, FreeCAD …)
these were exported from, so others can edit the design, and photos of each iteration.

What the enclosure holds: the A1S Audio Kit (with access to USB, the SD slot, RST and the
headphone jack), the 2.4" screen held upright, the speaker behind a grille, the buttons, and the
battery with its switch.
---
