<p align="center">
  <img src="docs/images/banner-v4.png" alt="Clean Air. Race in clean air. Everything you race with, in one free app. Overlays, race engineer, spotter, Pit Wall, broadcast tools, OBS and VR">
</p>

<h1 align="center">Clean Air</h1>

<p align="center"><b>Everything you race with, in one free app.</b></p>

<p align="center">
  <a href="https://github.com/cleanairhq/cleanairhq/releases/latest"><img src="https://img.shields.io/github/v/release/cleanairhq/cleanairhq?label=download&style=for-the-badge&color=31b6f2" alt="Download the latest release"></a>
  &nbsp;
  <img src="https://img.shields.io/badge/Windows%2010%20%2F%2011-64--bit-2b2f36?style=for-the-badge" alt="Windows 10 / 11, 64-bit">
  &nbsp;
  <img src="https://img.shields.io/badge/price-free-2b2f36?style=for-the-badge" alt="Free">
  &nbsp;
  <a href="https://discord.gg/eCnqstVmHq"><img src="https://img.shields.io/badge/chat-Discord-5865f2?style=for-the-badge&logo=discord&logoColor=white" alt="Join the Clean Air Discord"></a>
  &nbsp;
  <a href="https://ko-fi.com/cleanairhq"><img src="https://img.shields.io/badge/support-Ko--fi-ff5e6c?style=for-the-badge&logo=kofi&logoColor=white" alt="Support Clean Air on Ko-fi"></a>
</p>

<p align="center">
  <img src="docs/images/hero.png" alt="Clean Air on a qualifying lap at Road Atlanta: standings by class, the relative, the delta bar, lap timing and inputs over iRacing">
</p>

I built Clean Air because no app had everything I wanted, the good widgets were often behind a
subscription, and running several overlays cost frames. So it's one app, and Clean Air's core is free.
It's a one-person project: I build it on my own, and it grows with what I want in my own rig and
the best ideas from the people who race with it.

- **Free to race with.** Clean Air's core is free. New widgets arrive in early testing first.
- **Your sims.** iRacing and Le Mans Ultimate are fully supported. Assetto Corsa Competizione,
  Assetto Corsa EVO, Assetto Corsa, Assetto Corsa Rally, DiRT Rally 2.0, F1 25, Wreckfest 2, RaceRoom,
  Automobilista 2 (with Project CARS 2) and rFactor 2 are in early testing.
- **More than overlays.** A race engineer and spotter on the radio, a Pit Wall for a second
  screen, every widget in OBS, and a TV-style broadcast with your chat and your camera.
- **VR, very early.** Widgets in your headset through SteamVR or OpenXR. Pending beta test: expect problems.
- **Light.** A native Windows app, under 1% of your CPU with every widget on.
- **Read-only, except where you click.** It reads your sim's telemetry and never writes to your hardware. It changes a game's settings file in one place only: the setup buttons for DiRT Rally 2.0 and Wreckfest 2, which switch on the game's telemetry when you click, save a dated copy first and have an Undo. It sends a game two things: Assetto Corsa Competizione a message to register as a listener on its broadcasting connection (and to sign off when Clean Air closes), and iRacing camera and replay commands, only when you click a button in the Director.


**[Download the latest release](https://github.com/cleanairhq/cleanairhq/releases/latest)**, run it and click **Install**: no admin rights, and it updates itself.
Run your sim in borderless or windowed mode. **[Install, updates and checking your download →](docs/install.md)**

---

## One app, one switch for everything

<img src="docs/images/app-home.png" width="620" alt="Clean Air's Home page: Overlays, Pit Wall and VR on your screens, Broadcast and OBS & stream tools on stream, and Voice on the radio, each with what it's doing now and a way in, under the Overlays show bar">

Clean Air opens on Home: everything it puts out, grouped by where it goes (on your screens, on
stream and on the radio), each with its switch, what it's doing right now and a way in. The main
areas run across the top, and the pages of each are in a list on the left. **Overlays show** sits across the top of every page, so when your widgets come up is
always one click away: in the car, in a session, as soon as the game is open, or always.

**[Getting around the app →](docs/customize.md#getting-around)**

## Widgets

<img src="docs/images/widgets/standings.png" width="620" alt="Standings widget with GT3 and GT4 classes">

Relative, standings, spotter, fuel, track map, delta, inputs, tires and the rest, each moved,
sized and themed the way you like, with only the columns you want.

**[Every widget, with pictures and the sims each one works in →](docs/widgets.md)**

## Race engineer and spotter

<img src="docs/images/voice.png" width="620" alt="The Voice page in Clean Air: Radio check and the on/off switch at the top, then output, volume, how much it talks and your name, headset sound, radio click and salty language, and what it calls: spotter, flags, race, fuel, pit lane, drivers' names and the track guide">

A voice on the radio that calls cars alongside, your laps, the flags, fuel and pit stops, and
calls the corners by name at 25 iRacing track layouts. Every line is a whole recorded sentence, built in, so it
works offline.

**[What it says, and how to set it up →](docs/race-engineer.md)**

## Pit Wall and Live Feed

<img src="docs/images/pit-wall.png" alt="The Pit Wall on a 4K TV during qualifying at Road Atlanta: the live iRacing picture with standings, track map, weather, fuel, tires and the lap log around it">

A second screen with its own widgets around your game's live picture, for a TV, a spare monitor or
a team screen. Ready-made layouts for each game, or build your own.

**[The Pit Wall, the Live Feed and the Lap Map →](docs/pit-wall.md)**

## Broadcast

<img src="docs/images/broadcast.png" alt="The Open wheel broadcast template: a 20-car timing tower down the left, a fastest-lap banner, the name strip for the car on camera and a battle box along the bottom">

A TV-style broadcast in one OBS source: timing tower, name strip, battles, your stream chat and
your camera, with templates made for the game you're running. For TikTok and other phone streams, one
switch makes it a 9:16 phone broadcast, and you can add a phone Pit Wall as a wall of its own. It follows the race on its own: a flag
banner and caution count, the restart lineup under yellow, and a podium when the results go up.

**[Templates, scenes and pieces →](docs/broadcast.md)**

## Director

<img src="docs/images/director.png" width="620" alt="The Director page in Clean Air: a button for every iRacing camera, every driver in running order with class colours, and the replay controls">

A control panel for running your broadcast, on the page or popped out on a second screen: every
iRacing camera, every driver, the replay, your broadcast's graphics and your stream chat, one click
each. It sends iRacing a command only when you click.

**[Cameras, drivers, replay, graphics and chat →](docs/director.md)**

## Widgets in OBS

<img src="docs/images/obs.png" width="620" alt="OBS & stream tools in Clean Air: browser sources on, sharpness, frames a second and port, the steps for adding one to OBS and for phone streams, and the addresses of the broadcast, the Pit Wall and every widget, each with its size and a Copy button">

Every widget, and the whole Pit Wall, as its own Browser Source, with a transparent background and
sharp text at 1440p and 4K.

**[Setting it up in OBS →](docs/obs.md)**

## Career

<img src="docs/images/career.png" width="620" alt="The Career page: races, wins, podiums and average finish, licence cards with iRating, Safety Rating and the last 30 days, and an iRating chart over four months">

Every session you drive, saved on your PC: results, best laps, and in iRacing your licences,
iRating and Safety Rating over time.

**[More on Career →](docs/career.md)**

## Make it yours

<img src="docs/images/themes.png" alt="The same relative in the theme presets">

Themes from glass to broadcast, your own brand on every widget, your own colors for lap times, metric or
imperial for the whole app, and profiles that switch by themselves for your car, series or league.

**[Themes, units, profiles, layouts and hotkeys →](docs/customize.md)**

## VR (very early)

> [!WARNING]
> **VR is a very, very early feature, pending beta test.** It hasn't been used in a real headset by
> beta testers yet. Expect problems: it may not work with your headset, may put widgets in the wrong
> place and may cost frames. Try it in a test session, never in a race that matters.

Your widgets inside your headset, through SteamVR or OpenXR. Each widget has its own spot and size in
the headset, apart from your monitor layout. Press Ctrl+Shift+Z with the headset on to move and size
the panels from your keyboard.

**[Read this before you switch it on →](docs/vr.md)**

## Light on your rig

Under 1% of your CPU with every widget on, measured on a Ryzen 7 9800X3D.
**[The figures →](docs/performance.md)**

---

## What's new

**0.69: a color for a single piece.** In early testing: pick one piece of a widget, such as one number in Session Info or on a dashboard, and give it a color of its own. Resize a broadcast piece from any edge or corner, and hold Shift to size its text with it. Delta can compare with your personal best as well as the session best, and says which one it shows. Fixed: Delta outside iRacing compares with the lap you picked, the Live Feed comes back by itself after a stall, and saving a freeze report holds the app up for much less time.

**0.68: a new look for the app.** Home shows your screen, broadcast and Pit Wall in pictures, Layout shows your real widgets where you put them, and you can search widgets by name or by what they show. In early testing: your Pit Wall on a tablet or phone on your home network, data blocks that put one reading in a box of its own, and your team's name and logo on your screen, broadcast and Pit Wall. Fixed: a Pit Wall with Session Info, and Standings and Relative with a full last row, no longer slow every overlay down.

**0.67: F1 25.** In early testing: Clean Air reads F1 25's own telemetry, the Braking Cue can use your best pass through each corner, and the Odometer keeps a total for each car. Fixed: a widget changing size no longer costs frames in OpenXR headsets.

**0.66: your units, your lap colors, and DiRT Rally 2.0.** In early testing: set metric or imperial once on the General page and every widget follows, over the game, on the Pit Wall, on your phone and in OBS, with a choice of its own on any widget. Pick your own colors for the fastest lap, personal best, lap times and the lap counter. Clean Air reads DiRT Rally 2.0, and one click sets up its telemetry; Wreckfest 2 gets the same button. A Handbrake widget lights up like the brake light on your dash, with a handbrake bar for Telemetry. Flags is one widget now: it stays on screen, or shows only while a flag is out. Your race engineer and spotter drops the racing chatter under caution, and picks it up again at the green. Fixed: OBS, broadcast and VR pictures catch up again after a full PC held them back, sector boxes mark the sector you're in, and Lap Log keeps two laps with the same time.

**0.65: a black box, a braking cue and wheel buttons.** In early testing: the black box puts several widgets in one box, and you turn its pages with a key or a button on your wheel. Any shortcut in Clean Air can be a wheel or button box button. The Braking Cue counts three beats down to the braking point of your own best lap. In iRacing, a tire wear estimate fills the gap between pit stops, your race engineer and spotter counts you down to your pit stall, and the Track Map marks cars with a meatball. Turn the Track Map to the angle you like, search your widgets by name, and get widgets in the right place in Pimax recordings. Tire estimates may be against your league's or series' rules for online racing. Check before you use them. Use at your own risk. Fixed: the clutch reads the right way round in iRacing, and very large text fits better. In 0.65.1, in early testing: your race engineer and spotter calls your place when it changes, not at the line, and a shift beep sounds at the car's own shift point in iRacing and RaceRoom. Large text is back above 130%, Standings shows its last row whole, and passes under a full-course caution no longer count.

**Tire readings to improve the estimate.** The anonymous usage count now also sends the tire wear iRacing measures in the pits, with the car, track and conditions, so I can improve the tire wear estimate in later versions. No names or ids. Turn the count off on the About & updates page and this stops too.

**0.64: a tidier Pit Wall.** Standings fills its tile when the session stands still, as in a paused game. Race events, Lap Log and Traffic fit their text to the tile, with no cut words. Freeze reports say more, so a freeze you send in is easier to track down. The terms of use now spell out personal and commercial use.

Every release, and what changed in each, is on the
[releases page](https://github.com/cleanairhq/cleanairhq/releases).

---

## Questions

**[FAQ →](docs/faq.md)**: which sims, ACC, DiRT Rally 2.0 and Wreckfest 2 setup, OBS, running alongside SimHub, what it
sends online, and more. Questions or ideas? **[Join the Discord](https://discord.gg/eCnqstVmHq)**:
it's where new features get picked, and where you talk to me directly.

---
## Support Clean Air

Clean Air's core is free and will stay that way. It's built by one person, in my own time: every widget,
every release and every fix. If it helps your racing, a coffee on [Ko-fi](https://ko-fi.com/cleanairhq)
pays for the time that goes into new widgets, new sims and keeping up with every sim.

Not a tipper? Join the [Discord](https://discord.gg/eCnqstVmHq): it's where you get help, ask for
features and vote on what comes next. Tell me what you want in your setup and report what breaks.
That helps just as much.

---

## License

Clean Air is free for personal use: your own racing, your own streams, also when your channel earns money, and leagues that don't make a profit. Commercial use needs a commercial licence; until those are on sale, ask in the [Discord](https://discord.gg/eCnqstVmHq) to arrange one. It is proprietary software: share the [official download page](https://github.com/cleanairhq/cleanairhq/releases), not the file, and don't copy, modify or reuse any part of it. The full terms are in [LICENSE.txt](LICENSE.txt). Copyright © 2026 Timothy Wilson.

The app's source code isn't public. The track outlines
Clean Air builds from OpenStreetMap are published in [data/track-outlines](data/track-outlines)
under the Open Database License.
