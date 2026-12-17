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
subscription, and running several overlays cost frames. So it's one app, and all of it is free.
It's a one-person project: I build it on my own, and it grows with what I want in my own rig and
the best ideas from the people who race with it.

- **Every widget free, nothing locked.** New ones arrive in early testing first. No paid tier, no account, no ads.
- **Seven sims.** iRacing has everything. Le Mans Ultimate, Assetto Corsa Competizione, Assetto
  Corsa EVO, Assetto Corsa, Assetto Corsa Rally and Wreckfest 2 are in early testing.
- **More than overlays.** A race engineer and spotter on the radio, a Pit Wall for a second
  screen, every widget in OBS, and a TV-style broadcast with your chat and your camera.
- **VR, very early.** Widgets in your headset through SteamVR or OpenXR. Pending beta test: expect problems.
- **Light.** A native Windows app, under 1% of your CPU with every widget on.
- **Read-only, except where you click.** It reads your sim's telemetry and never writes to your game files or your hardware. It sends a game two things: Assetto Corsa Competizione a message to register as a listener on its broadcasting connection (and to sign off when Clean Air closes), and iRacing camera and replay commands, only when you click a button in the Director.


**[Download the latest release](https://github.com/cleanairhq/cleanairhq/releases/latest)**, run it and click **Install**: no admin rights, and it updates itself.
Run your sim in borderless or windowed mode. **[Install, updates and checking your download →](docs/install.md)**

---

## One app, one switch for everything

<img src="docs/images/app-home.png" width="620" alt="Clean Air's Home page: Overlays, Pit Wall and VR on your screens, Broadcast and OBS & stream tools on stream, and Voice on the radio, each with what it's doing now and a way in, under the Overlays show bar">

Clean Air opens on Home: everything it puts out, grouped by where it goes (on your screens, on
stream and on the radio), each with its switch, what it's doing right now and a way in. The menu
down the side follows the same groups. **Overlays show** sits across the top of every page, so when your widgets come up is
always one click away: in the car, in a session, as soon as the game is open, or always.

**[Getting around the app →](docs/customize.md#getting-around)**

## Widgets

<img src="docs/images/widgets/standings.png" width="620" alt="Standings widget with GT3 and GT4 classes">

Relative, standings, spotter, fuel, track map, delta, inputs, tyres and the rest, each moved,
sized and themed the way you like, with only the columns you want.

**[Every widget, with pictures and the sims each one works in →](docs/widgets.md)**

## Race engineer and spotter

<img src="docs/images/voice.png" width="620" alt="The Voice page in Clean Air: Radio check and the on/off switch at the top, then output, volume, how much it talks and your name, headset sound, radio click and salty language, and what it calls: spotter, flags, race, fuel, pit lane, drivers' names and the track guide">

A voice on the radio that calls cars alongside, your laps, the flags, fuel and pit stops, and
calls the corners by name at 25 iRacing track layouts. Every line is a whole recorded sentence, built in, so it
works offline.

**[What it says, and how to set it up →](docs/race-engineer.md)**

## Pit Wall and Live Feed

<img src="docs/images/pit-wall.png" alt="The Pit Wall on a 4K TV during qualifying at Road Atlanta: the live iRacing picture with standings, track map, weather, fuel, tyres and the lap log around it">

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

Themes from glass to broadcast, your own brand on every widget, and profiles that switch by themselves for your car,
series or league.

**[Themes, profiles, layouts and hotkeys →](docs/customize.md)**

## VR (very early)

> [!WARNING]
> **VR is a very, very early feature, pending beta test.** It hasn't been used in a real headset by
> beta testers yet. Expect problems: it may not work with your headset, may put widgets in the wrong
> place and may cost frames. Try it in a test session, never in a race that matters.

Your widgets inside your headset, through SteamVR or OpenXR.

**[Read this before you switch it on →](docs/vr.md)**

## Light on your rig

Under 1% of your CPU with every widget on, measured on a Ryzen 7 9800X3D.
**[The figures →](docs/performance.md)**

---

## What's new

**0.55: OBS on its own thread, and fresh sessions in every game.** Clean Air now draws every OBS source and broadcast piece away from the app's screen work: a heavy OBS setup costs about a tenth of what it did, and the broadcast window stays smooth. In ACC, Assetto Corsa, Assetto Corsa EVO, Assetto Corsa Rally and Wreckfest 2, practice, qualifying and the race are now separate sessions, so laps, fuel history and the Odometer's trip start fresh at each one. Track maps save in the background, every Pit Wall waits with placeholders until you're on track, and the race engineer and spotter stays silent in Assetto Corsa Rally.

**0.54: two new widgets from your requests, and Draws at.** The **Odometer** counts the miles you drive, on rolling number wheels, digital segments or the clean look, with a trip line, and carries on from the reading you had in another program. The **Pit plan** shows your next stop from the pit menu: fuel, tyres and pressures, the tank after, fast repair and tear-off. **Draws at** lets the Pit Wall and the broadcast window draw at 1440p, 1080p or 720p, for lighter PCs on big screens. And the spotter got sharper: slow means slow for that part of the track, no calls after your chequered, and your qualifying place once the times are in. 0.54.1 adds the **Clean Air Livery** theme, and Le Mans Ultimate now shows green on the Flag widget, reads your pit limiter and resets per-session widgets each session. 0.54.2 brings a brighter Clean Air blue across the app, the Clean Air themes and the icon. 0.54.3 adds the **whole field** to the Relative, a graphics card or processor choice for the broadcast window, and a steadier app under load. 0.54.4 keeps broadcast pieces inside the frame, so a Standings Strip on Largest shows whole cars.

**0.53: the Director.** A new page under On stream, and a window you can pop out on a second
screen, for running a broadcast: every iRacing camera, the whole field in running order, the
replay (incidents, laps, slow motion, straight back to live), the broadcast's graphics on and off
with a click, and the chat (pin a line, hide a line, clear it). The broadcast is now built where
it shows: click a piece on the frame and it opens in the widget editor with its own preview.
Broadcast pieces can follow the car on screen, and every widget that shows places can show them
at the line or in real time. 0.53.1 moves the running lap at the refresh rate you set, and 0.53.2 makes the OBS feed play back evenly: streaming at 60 frames a second? Set Frames a second to 60 under Browser sources in Clean Air, and the browser source's own FPS to 60.

Every release, and what changed in each, is on the
[releases page](https://github.com/cleanairhq/cleanairhq/releases).

---

## Questions

**[FAQ →](docs/faq.md)**: which sims, ACC and Wreckfest 2 setup, OBS, running alongside SimHub, what it
sends online, and more. Questions or ideas? **[Join the Discord](https://discord.gg/eCnqstVmHq)**:
it's where new features get picked, and where you talk to me directly.

---
## Support Clean Air

Clean Air is free and will stay that way. It's built by one person, in my own time: every widget,
every release and every fix. If it helps your racing, a coffee on [Ko-fi](https://ko-fi.com/cleanairhq)
pays for the time that goes into new widgets, new sims and keeping up with every sim.

Not a tipper? Join the [Discord](https://discord.gg/eCnqstVmHq): it's where you get help, ask for
features and vote on what comes next. Tell me what you want in your setup and report what breaks.
That helps just as much.

---

## License

Clean Air is free to use and to share. The app's source code isn't public. The track outlines
Clean Air builds from OpenStreetMap are published in [data/track-outlines](data/track-outlines)
under the Open Database License.
