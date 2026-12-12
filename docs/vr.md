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

Pick which widgets go in the headset; they keep their monitor layout and look. Set the distance,
size, height, opacity, and whether they sit in the cockpit or move with your head.

---

[Back to the README](../README.md)
