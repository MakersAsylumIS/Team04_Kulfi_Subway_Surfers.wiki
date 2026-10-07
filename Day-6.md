## DAY 6

**Theme:** 3D printing the enclosure (three iterations) · designing the pet's screen

### Plan
Give the pet a body, and work out what its screen should look like.

### What we did
- **3D printed the enclosure**, a base and a front, in **three iterations** before it was right,
  building on bkgoodman's [ESP32 D1 Mini Snap-Together Case](https://www.printables.com/model/84791-esp32-d1-mini-snap-together-case) (CC BY-NC).
  The latest files are [`base_v2.stl`](https://github.com/MakersAsylumIS/Team04_Kulfi_Subway_Surfers/blob/main/CAD/base_v2.stl)
  and [`front_v3.stl`](https://github.com/MakersAsylumIS/Team04_Kulfi_Subway_Surfers/blob/main/CAD/front_v3.stl)
  (see [Circuit & CAD Files](Circuit-&-CAD-Files)).
- Decided to hold the pet's screen **upright** (portrait).
- Built a **pet screen lab** in the web app: design the pet's screens in its own fonts and see them
  live on the real screen over USB, with our own pictures and text as layers.
- Tried video on the pet. Sending frames over USB was far too slow to look like video, so videos
  now live on the **SD card as MJPEG + WAV**, with the sound keeping the picture in time, plus a
  **media page** to put them there.
- Tried a startup animation, then took it out.

### What worked
- The third print.
- Designing screens on the real hardware without re-uploading the firmware.

### What failed
- The first two prints. _(Add what changed between iterations.)_
- Live video over USB: the link carries about 90 KB/s, and one full colour frame is 150 KB.

### What we learned
- Plan for several print iterations; measure the real parts before modelling.
- Keep anything that moves on the device itself; use the link only for small messages.

### Photos and videos
_Add photos of all three print iterations, and the pet in its case._
___
