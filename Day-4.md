## DAY 4

**Theme:** everything together · the phone drives the pet

### Plan
Make the app and the pet work end to end: pass a place, and the pet plays its story.

### What we did
- Built the **story player** firmware: Bluetooth, the screen and SD audio at the same time, with
  audio on its own core so screen drawing can't make it click.
- The app sends the story's id; the pet plays `/stories/<id>.wav`, shows the place and a progress
  bar, and reports playback back to the app. If the pet doesn't have the file, the phone plays it.
- Gave the pet a **face**: seven moods from the group's drawings (happy on arrival, sad on a
  disconnect, bored and sleepy when nothing happens), and an arrival message before each story.
- Added **showcase mode** to the app: stand at a spot, tap **Mark here**, and it becomes a story's
  place, so a demo can be a real GPS walk.
- Started the visitor version of the app: a full-screen map with light and dark themes.

### What worked
- Bluetooth while audio plays: the one integration risk we'd flagged. No stutter.
- The whole loop: app → Bluetooth → pet plays from SD → progress back to the app.

### What failed
- Big face redraws caused audio clicks until the face was drawn in small slices.

### What we learned
- Send the conclusion, not the input: the pet never needs your location, only "play this".
- Simulated rides let us test the whole thing at a desk.

### Photos and videos
_Add a video of a story starting on the pet when the app reaches a place._
___
