<p align="center">
  <img src="docs/images/banner.png" alt="Clean Air. Race in clean air. Everything you race with, in one free app. 46 widgets, race engineer, Pit Wall">
</p>

<h1 align="center">Clean Air</h1>

<p align="center"><b>Everything you race with, in one free app.</b></p>

<p align="center">
  <a href="https://github.com/itstimwilson/cleanairhq/releases/latest"><img src="https://img.shields.io/github/v/release/itstimwilson/cleanairhq?label=download&style=for-the-badge&color=3b9eff" alt="Download the latest release"></a>
  &nbsp;
  <img src="https://img.shields.io/badge/Windows%2010%20%2F%2011-64--bit-2b2f36?style=for-the-badge" alt="Windows 10 / 11, 64-bit">
  &nbsp;
  <img src="https://img.shields.io/badge/price-free-2b2f36?style=for-the-badge" alt="Free">
  &nbsp;
  <a href="https://discord.gg/eCnqstVmHq"><img src="https://img.shields.io/badge/chat-Discord-5865f2?style=for-the-badge&logo=discord&logoColor=white" alt="Join the Clean Air Discord"></a>
  &nbsp;
  <a href="https://ko-fi.com/twilson"><img src="https://img.shields.io/badge/support-Ko--fi-ff5e6c?style=for-the-badge&logo=kofi&logoColor=white" alt="Support Clean Air on Ko-fi"></a>
</p>

<p align="center">
  <img src="docs/images/hero.png" alt="Clean Air on a qualifying lap at Road Atlanta: standings by class, the relative, the delta bar, lap timing and inputs over iRacing">
</p>

I built Clean Air because no app had everything I wanted, the good widgets were often behind a
subscription, and running several overlays cost frames. So it's one app, and all of it is free.
It's a one-person project: I build it on my own, and it grows with what I want in my own rig and
the best ideas from the people who race with it.

- **47 widgets, nothing locked.** 25 widgets, plus 22 new ones in early testing. No paid tier, no account, no ads.
- **Five sims.** iRacing has everything. Le Mans Ultimate, Assetto Corsa EVO, Assetto Corsa
  Rally and Wreckfest 2 are in early testing.
- **More than overlays.** A race engineer and spotter on the radio, a Pit Wall for a second
  screen, every widget in OBS, and a TV-style broadcast with your chat and your camera.
- **VR, very early.** Widgets in your headset through SteamVR or OpenXR. Pending beta test: expect problems.
- **Light.** A native Windows app, under 1% of your CPU with every widget on.
- **Read-only.** It reads your sim's telemetry and never writes to the game, your files or your hardware.

---

## Install

Clean Air is in beta until 1.0. It updates itself, so fixes land as soon as they're out.

1. **[Download the latest release](https://github.com/itstimwilson/cleanairhq/releases/latest)**:
   `CleanAir-x.y.z.exe`. The `.zip` holds the same exe with the readme and licence notices.
2. Double-click the exe. If Windows shows *"Windows protected your PC"*, click **More info → Run anyway**.
   Releases aren't code-signed. To check your download is the real one, run
   `Get-FileHash .\CleanAir-x.y.z.exe` in PowerShell and compare it with the `sha256` in
   [latest.json](https://github.com/itstimwilson/cleanairhq/releases/latest/download/latest.json).
3. Click **Install**. It installs for your Windows account only, no admin rights needed.

**Run your sim in borderless or windowed mode.** Overlays can't show over exclusive fullscreen.

**Updates** are offered in the app with an **Update now** button, never while you're on track.
Your settings in `%APPDATA%\CleanAir` are never touched.

**Coming from Overcut or iRacing Overlay?** Same app, renamed. Installing replaces the old one and
keeps your settings, layouts and profiles.

**Uninstall** from Windows Settings → Apps → Installed apps → Clean Air.

Questions or ideas? **[Join the Discord](https://discord.gg/eCnqstVmHq)**: it's where new
features get picked, and where you talk to me directly.

---

## The widgets

Start with these. Every widget can be moved, resized, scaled from 65% to 200%, and given its own
opacity and show/hide rules.

### Relative
<img src="docs/images/widgets/relative.png" width="420" alt="Relative widget">

The cars around you with the real gap to each. Lapped cars in amber, cars lapping you in blue.
Pick your columns from iRating and licence to tyres and country flags, see who's in the pits,
and spot risky drivers in red, with how many times they've gone off, so you know who to give room.

### Standings
<img src="docs/images/widgets/standings.png" width="620" alt="Standings widget with GT3 and GT4 classes">

The whole field, class by class, with your class first. Pin the top 1 to 10, keep yourself in
view, and still see each other class's leaders.

### Spotter
<img src="docs/images/options-spotter.png" width="720" alt="Five spotter indicator styles: pill, bar, chevrons, bracket and glow">

Lights up on the side where a car is alongside, from the same signal as the game's own spotter.
Amber for one car, red for two-wide, in five styles.

### Fuel
<img src="docs/images/widgets/fuel.png" width="460" alt="Fuel widget with lap history, make-it-last targets and stint plan">

Plans your stint: use per lap from green laps, what you need to finish, what to save to make it
one more lap, and which lap to pit on and how much to add.

### Track map
<img src="docs/images/options-trackmap.png" width="720" alt="Track map in Circuit, Minimap and Lap bar modes">

The whole circuit, a minimap that follows you, or a lap bar, with the pit lane and corner numbers
and names. About 420 layouts are built in, so the map is there from the first second.

### Delta, inputs and shift lights

| | |
|---|---|
| <img src="docs/images/widgets/delta.png" width="380" alt="Delta"> | **Delta**: live delta to your best, optimal or session-best lap, with sectors and gaps ahead and behind. |
| <img src="docs/images/widgets/inputs.png" width="380" alt="Inputs"> | **Inputs**: pedal trace, gear, speed, an FFB meter to catch clipping, and steering. |
| <img src="docs/images/options-shiftlights.png" width="380" alt="Shift lights"> | **Shift lights**: the car's own shift points or yours, in the shape and colours you like. |

### All 47

**25 widgets:** Relative, Standings, Spotter, Traffic, Delta, Lap timing, Lap log, Splits,
Inputs, Shift lights, Fuel, Track map, Tyres, Pit helper, Session, Flags, Weather, Dash, G-force,
Suspension, Car attitude, Wheelspin, Brake temps, Damage and Stage profile.

**22 in early testing**, new and still being tried out in real races:
- **On track:** Radar, Faster classes, Standings strip, Delta trace, Lap time spread, Race events
  and Lap Map.
- **For your broadcast:** Timing Tower, On Camera, Battle Box, Race Ticker, Race info, Starting
  grid, Results, Pit lane, Driver card, Head to head, Camera car dash, Stream chat, Radio and
  Webcam.
- **For your PC:** Performance.

**[Every widget, with pictures and the sims each one works in →](docs/widgets.md)**

---

## Beyond overlays

### Race engineer and spotter on the radio

**In early testing.** Clean Air talks to you while you drive, in one casual voice, like someone
on the pit wall who knows you. Every line is a whole recorded sentence, and all 27,000 of them are
built into the app, so it works offline. Turn it on on the **Voice** page, pick your headset and
press Test.
- **Spotter:** car left, car right, three wide, clear, still there. Short and calm, and sharp
  when it's close. In iRacing, Le Mans Ultimate, Assetto Corsa EVO and Wreckfest 2.
- **Other drivers by name, and you by yours:** "Rodriguez is coming up on you." "Nice one, Tim."
  Thousands of surnames, said inside the sentence. Set your first name on the Voice page.
- **Your laps:** lap times in one breath against your best, a new personal best, and the corner
  where you lost or found time.
- **Qualifying:** where each timed lap puts you, a new fastest lap in your class, and "bring it
  back in" when your run is done. In solo qualifying, nothing about other cars.
- **Track guide:** on your first laps of practice and qualifying, each corner by name as you come
  up to it, with a tip. On 25 iRacing circuits, from Monza and Suzuka to Laguna Seca.
- **The race:** every flag, laps to go, battles, who pitted, risky drivers close by, and a debrief
  on the cool-down lap.
- **Fuel, tyres and pits:** stops to the end, when the window opens, laps of fuel left, a tyre
  going off or running hot, damage by corner, where you rejoin, rain and a drying track.
- **How much it says is up to you:** Quiet, Normal or Talkative, each kind of call on or off, a
  headset sound, a radio click, and **Salty language** for a pit wall that swears.

### Pit Wall

<img src="docs/images/pit-wall.png" alt="The Pit Wall on a 4K TV during qualifying at Road Atlanta: the live iRacing picture with standings, track map, weather, fuel, tyres and the lap log around it">

A second window with its own widgets, layout and settings, for a spectator TV, a spare monitor
or a team screen. It's set up on its own page and never changes the overlays over your game.
Full screen on any display, or in a window. Pick a ready-made layout or make your own: make
any widget bigger and the rest flow around it. It can show always, in a session, only in
the car, or only in races.

### Live Feed

<img src="docs/images/live-feed.jpg" alt="The Live Feed on the Pit Wall: the iRacing picture from the cockpit at Road Atlanta, with weather, fuel, inputs, tyres and the lap log below it">

Your game's picture in the middle of the Pit Wall, with your widgets around it. Fit it whole,
fill the tile, or crop it to any shape to cut out the game's on-screen boxes. It's off until you
add it, runs at 30 frames a second unless you raise it, and pauses whenever nothing can see it.

### Widgets in OBS

<img src="docs/images/obs.png" alt="The OBS page in Clean Air: browser sources switched on, sharpness, frames a second, and every widget's address with its size and a Copy button">

Switch on **OBS** in Clean Air and every widget gets its own address on your PC. In OBS, add a
**Browser Source**, paste the address and set the size shown next to it. The widget keeps its
own settings, size and theme, and its background stays transparent. It's drawn only while OBS
shows it and only when what it shows changes, up to 60 frames a second, and **2× sharpness**
keeps text crisp on a 1440p or 4K stream. A widget doesn't have to be on your screen to be on
stream. The whole Pit Wall has its own address too, listed first on the OBS page, with its
background and every tile as you laid them out.

### Broadcast

<img src="docs/images/broadcast.png" alt="The Open wheel broadcast template: a 20-car timing tower down the left, a fastest-lap banner, the name strip for the car on camera and a battle box along the bottom">

A whole TV-style broadcast in one OBS source, in early testing: a timing tower, a name strip for
the car on camera, a battle box and race news, laid out inside the safe area at the edges of the
picture. It has its own page and its own switch, apart from the Pit Wall and the OBS widgets.
- **Nine templates** from TV and league broadcasts: Open wheel, Endurance, Oval, Bottom bar,
  League, League night, Streamer, Head to head and Minimal.
- **Scenes:** a starting grid and event card before the green, the race, and the results after
  the flag. Auto switches with the session, or pick one yourself.
- **Your stream chat** from Twitch, YouTube or both, and **who's on the radio** as a lower third.
- **Your camera,** live in the broadcast window and on the Pit Wall, straight from your webcam or
  from OBS's projector of it, as a rounded box or a circle.
- **The camera car up close:** a driver card, a head to head with lap and sector times, and a
  dash with gear, speed and revs. A pit lane board shows stops and lane times.
- **A driver book** for broadcast names, three-letter codes, teams, team colours, countries and
  pictures, with CSV import and export.
- **Three broadcast looks:** Grandstand, Night Race and Paddock.
- **1080p, 1440p or 4K.** The same layout at every size, drawn sharp for it.
- **Make it yours:** drag pieces on a preview of the frame, size them, pick the corner each one
  holds as it grows, and add any other widget, like the track map or the flags. Give any piece its
  own theme, opacity and background, add columns to the Timing Tower, and pick what the name
  strip shows.
- **It follows the camera.** Switch cars while spectating or in a replay and the whole broadcast
  switches with it.
- **Its own window**, with your game behind it, for a second screen, a commentator or a capture
  card: full screen on any display, or a window sized to 1080p or 720p in one click. Black, dark
  or green screen behind it instead, if you'd rather.

<img src="docs/images/broadcast-streamer.png" alt="The Streamer broadcast template: a ten-car tower, who's on the radio up top, the stream chat with a highlighted Super Chat, the car on camera and its dash with gear, speed and revs">

### Lap Map

<img src="docs/images/lap-map.png" width="520" alt="The Lap Map close up at Spa's Bruxelles: the path in red, amber and green on the track, a red brake line, the slowest point at 69 km/h in 2nd, a green throttle line and blue ABS stripes">

A Pit Wall widget, in early testing: the lap you're driving, drawn where you drove it. Green on
throttle, red on brake, amber with both, blue where ABS worked and violet where the car slid.
Zoomed out it shows the whole track. Close up it turns with the car, and at each corner shows
where you braked and how fast you were going, your slowest point with speed and gear, and where
you got back on the throttle. In iRacing.

---

### VR (very early, pending beta test)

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

## Career

<img src="docs/images/career.png" width="720" alt="The Career page: races, wins and average finish, licence cards with iRating and Safety Rating, and an iRating chart over four months">

**In early testing.** Every session you drive is saved on your PC, and the Career page shows what
it adds up to.
- **In iRacing:** your licences, iRating and Safety Rating over time, an estimate of each race's
  iRating change until iRacing's own number comes in, and SoF.
- **In every sim:** your results, best laps, the days you drove, and every race with its field,
  your laps and what happened lap by lap.

**How it gets your iRating:** from the session information iRacing shares with apps while you
drive, the same data the Relative shows. There's no login and Clean Air never touches your
iRacing account. It also reads the telemetry files iRacing saves, so your past races fill in.
Everything stays on your PC, and you can turn recording off on the General page.

---

## Make it yours

<p align="center">
  <img src="docs/images/app-tour.gif" alt="A quick look around the Clean Air app: the widgets, the Relative, Standings and Track Map settings with live previews, the Layout page, the Pit Wall, the OBS page, themes and profiles">
</p>

**20 themes**, each with its own colours, fonts and panel style, and all of it adjustable.
Any widget can wear a different theme from the rest.
Channel and league themes wear your brand: its two-colour gradient on the header bars and a rim
around every panel, with your logo on the bar.

<img src="docs/images/themes.png" alt="The same relative in all 20 theme presets">

**Pick your columns**, from four to fourteen.

<img src="docs/images/options-tables.png" alt="The relative with four default columns, and with more added">

**Simple to set up.** Every widget is a tile with an on/off switch; click it for its own page
with a live preview.

<img src="docs/images/app-widgets.png" alt="The Clean Air app: widgets as tiles with on/off switches">

**Profiles that switch by themselves.** Make a profile for a car, a type of car (GT3, open-wheel,
ovals and more), a session type, a series or a league. When you get in the car, the profile that
fits best comes up. Your changes show at once and go into the profile when you save, so a
profile is always the way you left it.

<img src="docs/images/app-profiles.png" alt="The Profiles page: the profile on screen and why, every profile with what it comes up for, and the cars, types and sessions for the one selected">

<img src="docs/images/app-save-bar.png" alt="The bar across the top of the app when there are unsaved changes: Save to Default, Save as new profile and Discard">

- **Move things your way:** drag widgets on screen (Ctrl+Shift+E), or on the Layout page with snapping.
- **Show only when you want:** only in the car, hide in the garage and replays, or always.
- **Hotkeys** for edit mode, hiding everything, and any single widget.
- **Share** a profile or theme, or back up everything in one file.
- **Demo mode**, so you can set it all up with your sim closed.

---

## Performance

Each figure is Clean Air's total share of your CPU:

- **Every widget on:** 0.7–0.9%.
- **Every widget, plus the Pit Wall** full screen on a 4K TV with six widgets: 1.0–1.1%.
- **All of that, plus the Live Feed** at 30 frames a second: 1.2–1.35%, and 120 MB more memory.
  Before 0.20 the Live Feed alone took 2.4% and 350 MB. Higher frame rates cost more.

The **Performance** page shows the widgets and the Live Feed apart, so you can see the cost on
your own PC. Measured on a Ryzen 7 9800X3D with the demo race, as a share of the whole processor
the way Task Manager shows it.

---

## What's new

**0.44: a clearer usage count.** The anonymous count sends only a random number made up for your
install, the version and whether you're on track. Turn it off on the About & updates page and it
forgets the number.

**0.43: the Performance widget.** One line showing how your rig is coping: frame rate, frame time,
the lowest frame rate of the last 30 seconds, iRacing's main thread and your ping, next to your
CPU, GPU and memory. A number turns amber when it's what holds you back.

**0.42: VR, very early and pending beta test.** Your widgets inside your headset, through SteamVR
or OpenXR. It hasn't been used in a real headset by beta testers yet, so expect problems, and
read the [VR warning](#vr-very-early-pending-beta-test) before you switch it on.

**0.41: your camera, live.** The Webcam piece puts your camera on the Pit Wall, over the game and
in the broadcast window. Read your webcam directly, or show OBS's Windowed Projector so OBS keeps
the camera. Fill or fit, zoom, mirror, rounded or a circle, and it pauses whenever nobody can see it.
In 0.41.1, Stream chat's Twitch channel, YouTube channel and key moved into the piece's own settings.

**0.40: the race engineer knows the track.** Corners called by name on 25 iRacing circuits,
qualifying calls after every timed lap, a race debrief, pit strategy, and tyres and damage by
corner.

**0.39: a spotter for Assetto Corsa EVO,** problem reports you send only when you say so, and a
smoother Wreckfest 2 track map.

**0.38: the league broadcast pack.** Stream chat, who's on the radio, a starting grid, results,
a pit lane board, a driver card, a head to head, a camera car dash, scenes, a driver book, three
new templates and three broadcast looks.

**0.37: Wreckfest 2,** in early testing. **0.36: a new race engineer and spotter,** recorded from
scratch, with drivers by name and your brand on every widget. **0.34 and 0.35:** the Pit Wall and
broadcast at a third of the CPU in OBS, and the broadcast full screen and sharp on a 4K TV.

Every release, and what changed in each, is on the
[releases page](https://github.com/itstimwilson/cleanairhq/releases).

---

## FAQ

**Is it really free?** Yes, and it will stay that way.

**Which sims does it work with?** iRacing, Le Mans Ultimate, Assetto Corsa EVO, Assetto Corsa
Rally and Wreckfest 2. Clean Air finds the one you're running by itself. iRacing has every widget;
the other four are in early testing, and each widget's page says which sims it works in. The
[roadmap](ROADMAP.md) says what's next.

**How do I set up Wreckfest 2?** Go to **General → Wreckfest 2 setup** in Clean Air. It shows the
line to paste into the game's telemetry file and a button that opens the folder, then tells you
when telemetry is coming in. SimHub and other apps keep working alongside it.

**Does it work in VR?** No. The widgets, Pit Wall and Live Feed are for your monitors.

**Can I stream it in OBS?** Yes. Add any widget, or the whole Pit Wall, as a Browser Source from
the OBS page in Clean Air: see [Widgets in OBS](#widgets-in-obs). For a whole broadcast laid out
for you, turn on the [Broadcast](#broadcast) page.

**The Live Feed looks washed out or too dark.** Check your TV's HDMI range: set the TV and the
graphics driver both to Full, or both to Limited.

**Can I run it alongside SimHub or other overlays?** Yes. It only reads telemetry, so
it doesn't get in their way. If you use Clean Air's own spotter, turn the game's spotter off so
you don't hear two.

**Will it get me in trouble with my sim?** No. It only reads the telemetry each sim shares for
apps like this.

**Does it send anything online?** Two things, both completely optional: switch either off on the
**About & updates** page. The update check when the app starts, and an anonymous usage count. The
count sends a random number made up for your install, the app's version and whether you're on
track, every 10 minutes, so I can see how many people use Clean Air and how many come back. The
number is random: it isn't taken from your PC, your name or your sim account, and nothing about
your sessions is sent. Turn the count off and it stops straight away and forgets the number. If Clean Air crashes
or freezes, it keeps a short report and asks you whether to send it, with your user name, PC name,
folders and email taken out. Press **See what's sent** to read it first.

**My track map looks a bit off.** Drive one clean lap: Clean Air checks the built-in map against
your line and switches to yours if they disagree. For an exact map, record a few laps with Alt+L.

**Bug or idea?** Use **Report a problem** on the About page,
[open an issue](https://github.com/itstimwilson/cleanairhq/issues) or tell me on Discord, and I'll
fix it. The log in `%APPDATA%\CleanAir\logs` helps a lot.

---

## Support Clean Air

Clean Air is free and will stay that way. It's built by one person, in my own time: every widget,
every release and every fix. If it helps your racing, a coffee on [Ko-fi](https://ko-fi.com/twilson)
pays for the time that goes into new widgets, new sims and keeping up with every sim.

Not a tipper? Join the [Discord](https://discord.gg/eCnqstVmHq): it's where you get help, ask for
features and vote on what comes next. Tell me what you want in your setup and report what breaks.
That helps just as much.

---

## License

Clean Air is free to use and to share. The app's source code isn't public. The track outlines
Clean Air builds from OpenStreetMap are published in [data/track-outlines](data/track-outlines)
under the Open Database License.
