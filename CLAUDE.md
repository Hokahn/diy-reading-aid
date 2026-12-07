# Notes for further development: DIY reading aid

`lesehilfe.py` (picamera2 and gpiozero) shows the camera image full screen and changes zoom, brightness and contrast with four buttons. `lesehilfe.service` starts it at boot. CAD as `3D-CAD.stp`, print files in `3D-Print-STL/`.

It runs only on the Raspberry Pi with the camera. There are no automated tests. The setup steps are in the README. The device gets no clean shutdown, so keep the read-only overlay file system in mind before you add anything that writes to the SD card.

## Rules for this repository

- It is public (MIT). Publish only under the name Hokahn. Before every push, check files, images and built programs for real names, e-mail addresses and local user paths. Remove image metadata.
- Commit as `Hokahn <101795462+Hokahn@users.noreply.github.com>`.
- README text is plain English: short sentences, active voice, no dashes or semicolons.
- The owner writes in German (Swiss spelling) and likes to see a sketch or picture before a larger change.
