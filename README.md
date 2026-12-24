<p align="center"><img src="images/icon.png" width="128" alt="DropDeck icon"></p>

<h1 align="center">DropDeck</h1>

<p align="center"><strong>Live control studio for MilkDrop visuals</strong></p>

DropDeck plays MilkDrop and projectM presets, the visuals once supplied with Winamp, full screen on a second display while
you run the show from your Mac, your phone or a MIDI controller. It follows the beat, changes presets by itself when you want it
to, lays your logo, text and camera over them, and drives your lights to match.

![DropDeck with presets playing in Preview and PROGRAM, and the preset browser below](images/preview.png)

**[Download DropDeck](https://github.com/iamelwoodblues/DropDeck-releases/releases/latest)** ·
**[Read the wiki](https://github.com/iamelwoodblues/DropDeck-releases/wiki)**, which explains every feature and control

## What you need

- A Mac with Apple Silicon (M1 or later) and macOS 26 or later
- A second display for the visuals. With one screen they play in a window instead.
- MilkDrop presets. They're free, and the welcome screen shows where to get a big pack.

## Get started

1. Download DropDeck from the [latest release](https://github.com/iamelwoodblues/DropDeck-releases/releases/latest), unzip it
   and drag **DropDeck** to your Applications folder.
2. Open it. DropDeck isn't notarised by Apple yet, so macOS refuses the first time: go to **System Settings › Privacy &
   Security**, scroll down and click **Open Anyway**. From then on it opens normally, and updates itself.
3. Import presets from the welcome screen, click one to cue it in **Preview**, and press **Space** to take it live on the beat.

[Getting started](https://github.com/iamelwoodblues/DropDeck-releases/wiki/Getting-started) has every step, and
[Troubleshooting](https://github.com/iamelwoodblues/DropDeck-releases/wiki/Troubleshooting) helps when something goes wrong.

## Licences

DropDeck is free to download and use. Its source code isn't public.

It includes libprojectM 4.1.8 (LGPL-2.1) with DropDeck's changes, linked dynamically, so it can be replaced: it is
`DropDeck.app/Contents/Frameworks/libprojectM-4.4.dylib`. Each release has its complete source with those changes attached. The
changes on their own, and the script that applies them and builds the library, are in [`projectm/`](projectm/).

The licences of projectM and its parts, the fonts and the icons are in [`LICENSES/`](LICENSES/), and inside the app with those of the
Rust libraries. [Acknowledgements and licences](https://github.com/iamelwoodblues/DropDeck-releases/wiki/Acknowledgements-and-licences)
names them all, and the people whose work DropDeck builds on.
