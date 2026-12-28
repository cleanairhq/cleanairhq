# Every Clean Air widget

These widgets are part of Clean Air's free core: the finished ones, and the new ones in early testing. Every widget can be moved,
resized, scaled from 65% to 200%, and given its own opacity and show/hide rules. Each widget's
page in the app shows which sims it works in.

[Back to the README](../README.md)

- [Around you](#around-you): Relative, Standings, Spotter, Traffic, Slow car ahead, Safe to rejoin
- [Your lap](#your-lap): Delta, Lap timing, Lap log, Inputs, Shift lights
  - Splits: now in Lap Timing
  - Delta trace: now in Delta Bar
- [Race and car](#race-and-car): Fuel, Track map, Tires, Pit helper, Session, Flags, Weather, Dash, G-force
- [Car and rally stage](#car-and-rally-stage): Suspension, Car attitude, Wheelspin, Brake temps, Damage, Stage profile
- [In early testing](#in-early-testing): Radar, Handbrake, Standings strip, Lap time spread, Race events, Lap Map
  - Faster classes: now in Traffic
  - Delta trace: now in Delta Bar
- [For your broadcast](#for-your-broadcast), in early testing: Timing Tower, On Camera, Battle Box, Race Ticker, Race info, Starting grid, Results, Pit lane, Head to head, Camera car dash, Stream chat, Radio, Webcam
  - Driver card: now in On Camera
  - Classification: now in Results

---

## Around you

### Relative
<img src="images/widgets/relative.png" width="420" alt="Relative widget">

The cars around you with the real gap to each. Lapped cars in amber, cars lapping you in blue.
- Pick your columns and drag them into order: position, number, driver, gap, iRating,
  licence, last and best lap, places gained, tyres, pit stops, car maker, country flag.
- PIT and OUT badges, and a countdown for your own tow.
- Friends and teammates tinted; header and footer bars for SoF, laps left, incidents and more.
- Risky drivers in red, with how many times they've gone off or their safety rating, so you know
  who to give room.
- **The whole field:** pick Shows, The whole field, and it lists every car in road order from the leader back
  round the lap, with nobody in the middle and each gap to the car one row up.

### Standings
<img src="images/widgets/standings.png" width="620" alt="Standings widget with GT3 and GT4 classes">

The whole field, class by class, with your class first.
- Pin the top 1 to 10, keep yourself in view, and still see each other class's leaders.
- Official order or live order, and different columns for race, qualifying and practice.
- On the grid, before the green flag, the whole field shows in starting order.
- When it gets narrow, the least important columns drop out first.
- In Le Mans Ultimate, an **Energy** column (experimental) shows the fuel or energy each car has left. The Relative has it too.

### Spotter
<img src="images/options-spotter.png" width="720" alt="Five spotter indicator styles: pill, bar, chevrons, bracket and glow">

Lights up on the side where a car is alongside, from the same signal as the game's own spotter.
Amber for one car, red for two-wide. Five styles, with the size, position, colours and fade up to you.

### Traffic
<img src="images/widgets/traffic.png" width="320" alt="Traffic">

A faster class closing from behind, or a slower one you're about to catch.

**Faster classes**: now in Traffic. Set **Behind shows** to **When they reach you** for the faster cars catching you, the seconds until they reach you and the corner where they will. In early testing. iRacing and Le Mans Ultimate.

### Slow car ahead and Safe to rejoin

Two small iRacing widgets, off until you pick them. **Slow car ahead** warns when a car up the road is stopped, crawling, spun or off track, with how far ahead it is in metres or seconds: amber, turning red inside 2 seconds. It uses the same check as the spotter's call. **Safe to rejoin** shows when you're off track or stopped and reads the gap to the nearest car coming from behind: WAIT, CAREFUL or CLEAR.

---

## Your lap

### Delta, inputs and shift lights

| | |
|---|---|
| <img src="images/widgets/delta.png" width="380" alt="Delta"> | **Delta**: live delta to your best, optimal or session-best lap, with sectors and gaps ahead and behind. |
| <img src="images/widgets/deltatrace.png" width="380" alt="Delta trace"> | **Delta trace**: now in Delta Bar. Set **View** to **Trace across the lap** to see your delta drawn across the lap, green where you're ahead and red where you're behind, with your last lap behind it and the corners numbered. In early testing. |
| <img src="images/widgets/inputs.png" width="380" alt="Inputs"> | **Inputs**: pedal trace, gear, speed, an FFB meter to catch clipping, and steering, with your own wheel if you add a picture of it (a PNG with a transparent background). In early testing: a handbrake bar, off until you tick it. iRacing, Automobilista 2, Assetto Corsa EVO and Wreckfest 2. |
| <img src="images/options-shiftlights.png" width="380" alt="Shift lights"> | **Shift lights**: the car's own shift points or yours, in the shape and colours you like. In early testing: a shift beep at the car's own shift point in iRacing and RaceRoom, with its own volume and output, and it works with the widget switched off. |

### Lap timing, lap log and splits

| | |
|---|---|
| <img src="images/widgets/laptiming.png" width="320" alt="Lap timing"> | **Lap timing** and **Lap log**: current, last and best laps, sector splits, and every lap of the session, as a list or a graph. |
| | **Splits**: now in Lap Timing. Set **Sectors** to **A row each** for split times against your best, sector by sector, or evenly along a rally stage. |

---

## Race and car

### Fuel
<img src="images/widgets/fuel.png" width="460" alt="Fuel widget with lap history, make-it-last targets and stint plan">

Plans your stint: use per lap from green laps, what you need to finish, what to save to make it
one more lap, and which lap to pit on and how much to add.

### Track map
<img src="images/options-trackmap.png" width="720" alt="Track map in Circuit, Minimap and Lap bar modes">

The whole circuit, a minimap that follows you, or a lap bar, with the pit lane and corner
numbers. At 27 road courses the turn numbers follow the circuit's own list, and more than 100
layouts have corner names beside the numbers. About 420 layouts are built in, so the map is there
from the first second; record a few laps (Alt+L in the car) and Clean Air builds an exact map
from your own telemetry. In Le Mans Ultimate the map comes from the game itself.

### Everything else

| | |
|---|---|
| <img src="images/widgets/tires.png" width="320" alt="Tires"> | **Tires**: temperatures, pressures and wear per corner. Set **Tread temps** to **Numbers** to read the outer, middle and inner temperature of each tire, in early testing. |
| <img src="images/widgets/pit.png" width="320" alt="Pit helper"> | **Pit helper**: the speed limit and your pit service as you come in. |
| <img src="images/widgets/pitplan.png" width="320" alt="Pit plan"> | **Pit plan**: your next stop at a glance, from the pit menu: the fuel going in, the tyres being changed with their pressures, the tank after the stop, the compound, fast repair and tear-off. iRacing and Assetto Corsa Competizione. |
| <img src="images/widgets/odometer.png" width="320" alt="Odometer"> | **Odometer**: the miles or kilometres you've driven, on rolling number wheels, digital segments or the clean look, with a trip line for this event. Set your reading from another program and it counts on from there, saving as you drive. |
| <img src="images/widgets/session.png" width="320" alt="Session"> | **Session**: time left, your place, incidents and SoF in one strip. |
| | **Flags**: the flag that's out right now, big and clear, or as a trackside LED panel. In early testing: set **Shows** to **Only while a flag is out** and the box comes up with a flag and goes again after it. |
| | **Weather**: air and track temperature, rain and wind. In Assetto Corsa Competizione, tick **Track grip** to see the game's own word for the grip, and **Forecast strip** for the rain now, in 10 minutes and in 30 minutes, both in early testing. |
| | **Dash**: a compact dash of the numbers you pick. |
| | **G-force**: cornering and braking force, with a short trail. |

---

## Car and rally stage

What the car itself is doing. Suspension and Car attitude work in every sim; the others need data
only some sims share.

| | |
|---|---|
| | **Suspension**: travel at each corner, and air time over jumps. |
| | **Car attitude**: pitch and roll, drawn as the car from the side and from behind. |
| | **Wheelspin**: spin and lock-ups at each wheel. Le Mans Ultimate, Assetto Corsa EVO, Assetto Corsa Rally and DiRT Rally 2.0. |
| | **Brake temps**: each corner's brake temperature, from cold to fading. Le Mans Ultimate, Assetto Corsa EVO, Assetto Corsa Rally and DiRT Rally 2.0. |
| | **Damage**: body and suspension damage, part by part. Le Mans Ultimate, Assetto Corsa EVO, Wreckfest 2 and rFactor 2. In Le Mans Ultimate and rFactor 2 it draws the car from above and colors each part of the body by how badly it is hit, in early testing. |
| | **Stage profile**: the rally stage's climbs and drops, with you on it and the climb left. Assetto Corsa Rally and DiRT Rally 2.0. |

---

## In early testing

New widgets, tried out in real races before they lose the *early testing* badge.

| | |
|---|---|
| <img src="images/widgets/radar.png" width="380" alt="Radar"> | **Radar**: the cars around you from above, the ones alongside marked. The Spotter also gets blind-spot bars that fill as a car comes alongside. iRacing, Le Mans Ultimate and Wreckfest 2. |
| <img src="images/widgets/closing.png" width="380" alt="Faster classes"> | **Faster classes**: now in Traffic. Set **Behind shows** to **When they reach you**. iRacing and Le Mans Ultimate. |
| | **Handbrake**: a light that comes on with your handbrake, like the brake light on a dash, in red or amber, with the amount in % if you want it. iRacing, Automobilista 2, Assetto Corsa EVO and Wreckfest 2. |
| <img src="images/widgets/ticker.png" width="380" alt="Standings strip"> | **Standings strip**: the standings in one line across your screen, around you or the whole field, for streams and ultrawide screens. |
| | **Delta trace**: now in Delta Bar. Set **View** to **Trace across the lap**. |
| <img src="images/widgets/spread.png" width="380" alt="Lap time spread"> | **Lap time spread**: your class laid out by lap time, with you, your friends and the fastest marked, and your gap to P1 pace. iRacing and Le Mans Ultimate. |
| <img src="images/widgets/events.png" width="380" alt="Race events"> | **Race events**: off-tracks, pit stops, passes and incidents as they happen, for you, your rivals or everyone. iRacing, Le Mans Ultimate and Assetto Corsa EVO. |
| <img src="images/lap-map.png" width="380" alt="Lap Map"> | **Lap Map**: a Pit Wall widget that draws the lap you're driving where you drove it, with your braking, slowest point and throttle at each corner. iRacing. |
| <img src="images/widgets/tow.png" width="380" alt="Tow"> | **Tow**: what the car ahead is worth to you. It learns your clean-air speed down each straight, then shows the speed and the time a tow gains you there, for each straight, the lap and the session. Two styles: a card from above, or vertical, where you drive up into the tow. iRacing and Le Mans Ultimate. |
| **Performance** | **Performance**: one line showing how your rig is coping: frame rate, frame time, the lowest frame rate of the last 30 seconds, iRacing's main thread and your ping, next to your CPU, GPU and memory. A number turns amber when it's what holds you back. CPU, GPU and memory in every sim; frames and ping in iRacing. |

---

## For your broadcast

Made for the [Broadcast](broadcast.md) page, and each one works in OBS on its own too.
All in early testing.

| | |
|---|---|
| <img src="images/widgets/bc-tower.png" width="160" alt="Timing Tower"> | **Timing Tower**: the running order the way TV shows it, with three-letter names, class colours and the car on camera lit up. Gaps to the car ahead or the leader, plus last lap, best lap, places gained, pit stops and iRating if you want them. |
| <img src="images/widgets/bc-oncamera.png" width="380" alt="On Camera"> | **On Camera**: a name strip for the car on camera, with position, number, flag, iRating and licence, and the gaps, laps, tyre and stops you pick, in your order. Set **Layout** to **Card with picture** for a card with the driver's picture, team and car. |
| <img src="images/widgets/bc-battle.png" width="260" alt="Battle Box"> | **Battle Box**: appears when two cars are close and shows the fight and the gap. |
| <img src="images/widgets/bc-feed.png" width="380" alt="Race Ticker"> | **Race Ticker**: race news as it happens: fastest laps and pit stops, each held on screen for a few seconds. |
| <img src="images/widgets/bc-raceinfo.png" width="380" alt="Race info"> | **Race info**: the event card before the green: series, track, length, field, SoF, weather and each class. |
| <img src="images/widgets/bc-grid.png" width="380" alt="Starting grid"> | **Starting grid**: the grid two by two, with teams, a page at a time. |
| <img src="images/widgets/bc-results.png" width="380" alt="Results"> | **Results**: the finishing order after the flag, with team, laps, best lap, stops, places gained and the gap. Set **Layout** to **Two columns** to fit more of the field on a page. |
| <img src="images/widgets/bc-pitlane.png" width="380" alt="Pit lane"> | **Pit lane**: who's in the pits, which stop it is and how long they've been in the lane. |
| <img src="images/widgets/bc-driver.png" width="380" alt="Driver card"> | **Driver card**: now in On Camera. Set **Layout** to **Card with picture** for the car on camera up close: picture, country, team, car, iRating, licence, best and last lap. |
| <img src="images/widgets/bc-h2h.png" width="380" alt="Head to head"> | **Head to head**: the car on camera against the car ahead, lap by lap and sector by sector, with the gap and who's pulling away. |
| <img src="images/widgets/bc-dash.png" width="300" alt="Camera car dash"> | **Camera car dash**: the camera car's pedals, gear, speed and revs. |
| <img src="images/widgets/bc-chat.png" width="380" alt="Stream chat"> | **Stream chat**: your Twitch chat, your YouTube live chat, or both mixed. Mods, members and Super Chats stand out. Twitch needs only your channel name; YouTube uses your own free API key, and the Chat tab under OBS & stream tools shows you how to get one. |
| <img src="images/widgets/bc-radio.png" width="300" alt="Radio"> | **Radio**: a lower third with the driver who's talking, in their team colour. |
| <img src="images/widgets/bc-flag.png" width="380" alt="Flag banner"> | **Flag banner**: a broadcast piece; for your own screen, use **Flags**. A banner in the flag's colour for a few seconds when it changes: full-course caution with its number and the laps to go, green, white and chequered. |
| <img src="images/widgets/bc-cautions.png" width="120" alt="Caution counter"> | **Caution counter**: the race's caution count, lit while one is out. Set it right from a Stream Deck if you join late. |
| <img src="images/widgets/bc-restart.png" width="380" alt="Restart lineup"> | **Restart lineup**: under a caution, the field two by two in the order iRacing lines it up behind the pace car. |
| <img src="images/widgets/bc-podium.png" width="380" alt="Podium"> | **Podium**: the top three on a podium when the results are in, with their pictures, the gaps and the fastest lap. |
| <img src="images/widgets/bc-classification.png" width="380" alt="Classification"> | **Classification**: now in Results. Set **Layout** to **Two columns** for the full finishing order, a page at a time, with the gaps and the fastest lap. |
| <img src="images/widgets/bc-topbar.png" width="380" alt="Top bar"> | **Top bar**: the lap, the leaders with their pictures and the next cars' intervals in one strip across the top. |
| | **Webcam**: your camera, live on the Pit Wall, over the game and in the broadcast window. Read your webcam directly, or show OBS's Windowed Projector so OBS keeps the camera. Fill or fit, zoom, mirror, rounded corners or a circle. |

Names, codes, teams, team colours, countries and pictures come from the **driver book** on the
Drivers & friends page, and show on every widget.
