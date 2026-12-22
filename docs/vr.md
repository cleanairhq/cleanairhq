# VR (very early, pending beta test)

[Back to the README](../README.md)

> [!WARNING]
> **VR is a very, very early feature, pending beta test.** It hasn't been used in a real headset by
> beta testers yet. Expect problems: it may not work with your headset or setup, it may put widgets
> in the wrong place, and it may cost frames in the headset. It's off until you switch it on. Try it
> in a test session first, never in a race that matters, and tell us how it went on
> [Discord](https://discord.gg/eCnqstVmHq) (your headset, your VR software, what you saw).

The VR page puts your widgets inside your headset, two ways:

- **SteamVR:** for games running in SteamVR (Index, Vive, Quest over Steam Link, Virtual Desktop in
  SteamVR mode). Clean Air never starts SteamVR; the widgets join once it's running.
- **OpenXR:** for games on any OpenXR runtime (Meta, Pimax, Varjo, Virtual Desktop's VDXR,
  SteamVR's own OpenXR). A small Clean Air layer adds the widgets to the game's picture, the way
  OpenKneeboard and OpenXR Toolkit work. It's set up only while VR is on, and loads into Direct3D 11
  and 12 games started after that. A game run as administrator won't load it. Check your game's
  and your league's anti-cheat rules before using it online.

Pick which widgets go in the headset; they keep their look. Set the distance,
size, height, opacity, and whether they sit in the cockpit or move with your head.

## Your VR layout

**In early testing.** Each widget has its own spot and size in the headset, so moving one on your
monitor leaves your VR layout alone. If you used VR in an
earlier version, your panels start where they were.

On the VR page, pick a widget and drag it to place it. Drag the corner of the panel you picked to
size it, and the Size slider follows. Size goes from 20% to 400%.

## Place your panels with the headset on

**In early testing.** Press **Ctrl+Shift+Z** while your headset is showing the widgets.

| Key | What it does |
|---|---|
| Arrow keys | Pick a panel |
| W, A, S, D | Move it |
| Q | Make it smaller |
| E | Make it bigger |
| Shift+Q | Bring it closer |
| Shift+E | Push it further away |
| Home | Put it back in its starting spot |
| Esc | Close and save |

It also closes and saves after 30 seconds without a key, and the keys go back to the sim. You can
change every one of these keys on the Hotkeys page, and the VR page links there. To open it from
your wheel, map a button to F13 to F24 in your wheel software and set that key.

---

[Back to the README](../README.md)
