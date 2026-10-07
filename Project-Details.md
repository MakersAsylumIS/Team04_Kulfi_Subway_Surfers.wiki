## Project Title
**Play it Forward: stories of the places you pass**

A location-triggered story app for Mumbai commuters, with an optional companion object, "the pet".
___

## Problem Statement

Mumbai commuters pass the same places twice a day, every day, and have stopped noticing them. We
cross paths with thousands of people and hundreds of places every day, and know almost nothing
about any of them: what was there before the road, what happened there, what everyone walks past.

Location-based audio stories have been tried many times (Detour, VoiceMap, Echoes), but every one
is built for someone's **first** visit: a tour. A commuter is on their **thousandth** trip past
Dadar and doesn't want a tour guide. Nothing is built for the daily commute, where the problem
isn't finding your way but having stopped looking.

From our fieldwork across the city (Lower Parel → Ghatkopar → CSMT → Nariman Point → Aarey →
Powai): boredom on the commute isn't a property of the journey but of **repetition** (kids loved
the same carriage adults called boring), and connection between strangers isn't absent but
**gated** behind a visible need.
___

## Solution

**The app** (a web app, works on any phone):

1. Tap **Start journey**. It keeps the screen on and follows your location: a travel mode you
   switch on, like a music player.
2. As you pass a place with a story, it plays: a short audio story, with the text and its source
   one tap away. Place-based, not transport-based: by train, bus or on foot, near Bandra you hear
   about Bandra.
3. A story plays **once per journey**, and only after **two location fixes** inside its area, so a
   bad GPS fix on a moving train can't set it off a kilometre early.
4. Quiet on purpose: no points, streaks, profiles or feeds.

**The pet** (optional): an ESP32-A1S Audio Kit with a 2.4" colour screen, a speaker and an SD card,
in a 3D-printed case. It pairs with the phone over Bluetooth LE. When a story is due, the phone
sends only its id; the pet plays the recording from its own SD card, shows the place and progress,
and reacts with a face (happy on arrival, sad when the phone disconnects, bored and sleepy when
nothing happens). Three buttons: power/sleep, story (pause, skip, replay) and volume. **Audio and
your location never leave the phone**: the pet is told what to play, not where you are.

**Tools we built along the way:** a test tool with simulated train rides (so everything can be
built and demonstrated indoors), a "Mark here" setup for showcases, a pet screen lab to design the
pet's screens live on the real hardware over USB, and a media page to put videos and animations on
the pet's SD card.

Stack: React + TypeScript web app (no backend), Leaflet + OpenStreetMap, Web Bluetooth, Web
Serial; Arduino firmware on the ESP32 (NimBLE, arduino-audio-tools, Adafruit ST7789, JPEGDEC).
___

## Additional Information

- **Why web, not a native app:** the web can't notice places in the background, which is why the
  app is a travel mode you switch on. We chose it anyway: the only phone we had was an iPhone and
  the only laptop a Windows Surface, the most expensive pair for native development. A native port
  is documented for later.
- **Why the pet plays the audio:** the audio board exists for its codec, jack and SD slot; when the
  phone played everything, the pet was decoration.
- **Why Bluetooth, not Wi-Fi:** power (hours vs days on a small cell), it reconnects silently, and
  only Bluetooth can sense another pet nearby. Pet-to-pet ("I passed this story") is designed as four
  bytes in a Bluetooth advertisement: two strangers exchange less than a word.
- **iPhones** can't pair with the pet (no Web Bluetooth on iOS), so the app is complete without it.
- **Next:** real stories with recordings and sources, a battery and power switch, the pet's
  portrait screen designs, and the open product questions: what happens on the hundredth pass of
  the same place, and should stories depend on direction of travel?
- Everything is open: MIT (software), CERN-OHL-S-2.0 (hardware), CC BY 4.0 (documentation).
  Full write-up in the repository's [Documentation](https://github.com/MakersAsylumIS/Team04_Kulfi_Subway_Surfers/tree/main/Documentation).
___

## TLDR

Stories about the Mumbai places you pass, played as you travel. A pocket pet with a screen and speaker can play them too.
___
