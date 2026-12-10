# Distortion tuning tools (Pimax Dream Air)

Two self-contained web pages (no installation, no dependencies) for tuning CustomHeadsetOpenVR distortion profiles,
and an example profile. Made for the Pimax Dream Air; the editor's base curve is the built-in "Dream Air Default".

| File | What it is |
|---|---|
| `profile_editor.html` | Profile editor: on the desktop and **live in VR** (WebXR) |
| `binocular_check.html` | WebXR test: are the left and right eye images aligned? |
| `profiles/Dream Air Pimax Centre (tuned).json` | Example profile (see below) |

## Requirements
- Chrome or Edge on the Windows PC, with the page **opened as a local file** (download it; live saving uses the File
  System Access API, which does not work from a web server or in other browsers).
- For the VR parts: SteamVR as the **active OpenXR runtime**, headset running with CustomHeadsetOpenVR.

## Profile editor
1. Open `profile_editor.html` in Chrome/Edge.
2. **Open and link file…** and pick a profile in `%APPDATA%\CustomHeadset\Distortion\` (or **Create linked file…**).
   The file name is the profile name the driver shows.
3. Select that profile in the CustomHeadset settings. From now on every change is saved to the file and the driver
   reloads it about a second later.

On the desktop: drag the points (change vs. Dream Air Default, % of display radius; Shift = fine steps), lock the inner
points, undo. A grid preview shows the change (exaggerated). Red/blue colour correction and other keys of an opened
profile are kept.

### VR tuning mode
**Enter VR tuning** starts a WebXR session with test patterns and a panel below your view. You edit the linked profile
while wearing the headset and see the real result after each change.

Channels: shape (green curve), red vs. green, blue vs. green (colour correction, % of the green radius), lens centre
(`offsetX` / `offsetY`).

Patterns:
- **Cube grid at infinity:** all lines are straight, so when you turn your head they must stay straight and still.
- **Angle rings** around each eye's lens centre; the ring of the selected point is dashed orange.
- **Near wall** at 1.5 m.
- **Focus dot:** keep the head still and follow the dot with your eyes.
- **Red + green / blue + green rings:** yellow / cyan where the colour correction is right. These two patterns edit the
  red / blue curves directly (one row each on the panel).

Line density of the patterns can be doubled / halved (1.25°–20°, 2.5–40 cm).

| Action | Right wand | Left wand | Xbox controller | Keyboard |
|---|---|---|---|---|
| Previous / next point | pad left / right | | D-pad left / right | ← / → |
| Value up / down (hold to repeat) | pad up / down | | D-pad up / down | ↑ / ↓ |
| Fine steps (0.01 instead of 0.05) | hold trigger | | hold RB or RT | hold Shift |
| Undo | grip | | B | U |
| Channel | | pad up / down | X / LB | C |
| Test pattern | | pad left / right | A | P |
| Line density | | click pad centre (cycles) | right stick up / down | + / − |
| Show / hide panel | | trigger | Y | H |
| Re-centre patterns and panel | | grip | View or Menu | R |

Tested with HTC Vive wands and an Xbox controller. The keyboard and Xbox controller need the browser window to have
focus.

## Binocular alignment check
Shows split marks: half of each cross to the left eye, half to the right. When both eyes' images are aligned they fuse
into whole crosses; an offset shows as a step. Keys (or wand): M / Space / trigger = next pattern (split crosses, dash
grid, plain grid), S / grip = swap the halves between the eyes (a real offset changes direction), E / touchpad click =
both eyes / left only / right only. More keys are listed on the page.

Note: it shows image offsets between the eyes, but it cannot measure the eye rotation (canting) setting, because the
eyes' vergence compensates a rotation error.

## Example profile: Dream Air Pimax Centre (tuned)
"Dream Air Default" with the **lens optical centre** of Pimax's own Dream Air distortion mesh: `offsetX -2.71`
(towards the nose) and `offsetY 0.9` (up), the values of the built-in "Dream Air like Pimax". On the headset it was
made for, adding this centre offset fixed a convergence problem (eyes straining, especially on distant objects) that
had needed eye rotation 3.6° to compensate; with it, the default **eye rotation 2.0** works. The outer points and
colour correction were tuned by hand on that one headset and face, so treat it as a starting point, not a calibration.

Copy it to `%APPDATA%\CustomHeadset\Distortion\` and select it in the CustomHeadset settings.

## Licence
GPL-2.0, like the rest of this repository. The editor contains the Dream Air Default curve from
`DistortionProfileConstructor.cpp`.
