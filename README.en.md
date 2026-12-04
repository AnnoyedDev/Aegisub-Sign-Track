<div align="center">

<img src="docs/logo.png" width="96" alt="">

# AegiSignTrack

Track a sign, mask it and typeset over it for Aegisub, in one window.

[Français](README.md) | **English**

[![Licence: CC BY-NC-SA 4.0](https://img.shields.io/badge/licence-CC%20BY--NC--SA%204.0-1689C6)](LICENSE)

</div>

AegiSignTrack follows something in the video and writes the matching ASS lines: a mask over the original
sign, your text on top of it, or only the motion applied to existing lines. It is a Rust program (Linux,
Windows) plus a Lua plugin for Aegisub.

![AegiSignTrack while the sign slides into the picture](docs/demo.webp)

## Features

- Point or area tracking: translation, scale, rotation, shear, perspective, mesh.
- Handles fades, hidden, covered or off-screen objects, and flat areas with no texture.
- Mask as a flat colour, gradients or a vectorised image (heavy on the script).
- Styled text, or motion applied to lines already written in Aegisub.
- Export to Aegisub, the clipboard, an `.ass` file, or tracking data (After Effects, Power Pin).
- Several objects in the same shot.

## Install

1. Download the latest [release](https://github.com/AnnoyedDev/Aegisub-Sign-Track/releases)
   (program and plugin).
2. Install `ffmpeg` and `ffprobe` (PATH, next to the program, or a folder chosen in the settings).
3. Copy `aegisigntrack.lua` into Aegisub's `automation/autoload`
   (`~/.aegisub/automation/autoload/` or `%APPDATA%\Aegisub\automation\autoload\`).
4. If the program is not in the PATH: *Automation > AegiSignTrack > Tracker path*.

Build it yourself: `cargo build --release`. For Windows from Linux (with `mingw-w64-gcc`):

```sh
rustup target add x86_64-pc-windows-gnu
cargo build --release --target x86_64-pc-windows-gnu
```

## Usage

In Aegisub, select the sign's lines and run *Automation > AegiSignTrack > Track selection*. Without
Aegisub, start the program and open (or drop) a video.

1. **Tracking**: pick *Points* or *Area*, draw the selection, choose a profile (*Still sign*,
   *Scrolling*, *Fade*...) then *◀ All ▶*. If the track slips, move the selection back on the bad frame
   and track again from there.
2. **Mask**: tick *Export the mask*, then set colour (eyedropper), blur (*Measure*), margin, gradients
   or an image.
3. **Text**: tick *Export the text* and click to place it. Aegisub lines can be imported and each one
   tracked over its own duration. The *Attachment plane* lays the text in perspective on a surface, and
   *Correct here* realigns it when the artwork is redrawn mid-shot.
4. **Export**: *Send to Aegisub* (undo with Ctrl+Z) or *Copy for Aegisub*. A summary shows the line
   count, the frames to check and the size added. With neither mask nor text, only the motion goes onto
   the selected lines.

Settings and work in progress come back when you reopen the same script or video.

## Shortcuts

| Key | Action |
|---|---|
| ← → or Alt+Q / Alt+D | Previous / next frame |
| Space | Play, pause |
| Ctrl+Z, Ctrl+Shift+Z | Undo, redo |
| H | Hide overlays |
| F or Ctrl+0 | Fit the whole video |
| Wheel | Zoom |
| Alt+wheel / Shift+wheel | Resize / rotate the selection, mask or text |
| Hold right click | Pan |

## Checking

On the timeline each frame is green (tracked), orange (estimated, worth checking) or grey (covered, not
exported). *◀ estimated* and *estimated ▶* jump between them. The *View* menu has the confidence curve,
a grid on the object, the path of the centre (drag a point to fix it) and the *Straightened view*, which
shows the object face-on: if it moves in there, the track is wrong.

![The straightened view, bottom left of the window](docs/verification.webp)

## Hard cases

| Situation | Fix |
|---|---|
| Very fast motion | *Search* on *Large*, area drawn where the object is whole |
| Sudden jump or swing | *Area* with *Realign on the start frame* |
| Text shakes | The area is too far from the text: *Put the area near the text* |
| Object squashed or seen at an angle | Tick *Shear* or *Perspective* before tracking |
| Bending surface | *Mesh* |
| Object hidden for a while | *Area* with *Realign*: the path is carried on, then picked up again |
| Page turn, shutter | *Covering* under *Other tracking* |
| Fade | Tick *Opacity* before tracking |
| Plain object, no texture | *Area* on its edges, *Automatic* channel |
| Object appears suddenly | Start on a frame where it is visible and use *◀ Track* |
| Sign leaves before the end | *Advanced > Extrapolate* |
| Data from Mocha or Blender | *Advanced > Import tracking data...* |

## Examples

<table>
<tr>
<td align="center" width="25%"><img src="docs/exemples/1-01.webp" width="210" alt="Translation"><br><sub>Translation</sub></td>
<td align="center" width="25%"><img src="docs/exemples/1-04.webp" width="210" alt="Rotation"><br><sub>Rotation</sub></td>
<td align="center" width="25%"><img src="docs/exemples/1-07.webp" width="210" alt="Perspective"><br><sub>Perspective</sub></td>
<td align="center" width="25%"><img src="docs/exemples/1-08.webp" width="210" alt="Occlusion and leaving the frame"><br><sub>Occlusion, leaving the frame</sub></td>
</tr>
<tr>
<td align="center" width="25%"><img src="docs/exemples/1-05.webp" width="210" alt="Fade"><br><sub>Fade</sub></td>
<td align="center" width="25%"><img src="docs/exemples/2-03.webp" width="210" alt="Squashing object"><br><sub>Shear</sub></td>
<td align="center" width="25%"><img src="docs/exemples/2-08.webp" width="210" alt="Book in perspective"><br><sub>Book in perspective</sub></td>
<td align="center" width="25%"><img src="docs/exemples/2-09.webp" width="210" alt="Handheld camera"><br><sub>Handheld camera</sub></td>
</tr>
</table>

## Tests

`cargo test --release` (needs ffmpeg).

## Licence

CC BY-NC-SA 4.0, © 2026 AnnoyedDev. No commercial use. Shared modified versions keep the same licence.
See `LICENSE`.
