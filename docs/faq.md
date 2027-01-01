# FAQ

[Back to the README](../README.md)

**Is it really free?** Yes. Clean Air's core is free and will stay that way.

**Can I use it for my channel, my league or my business?** Your own racing and your own streams are free, also when your channel earns money. Leagues that don't make a profit are free too. Paid broadcast production, sim centers, paid coaching, and events or leagues run for profit need a commercial licence. If someone is paid to produce a broadcast, the licence is theirs to get, never the drivers'. Until commercial licences are on sale, ask in the [Discord](https://discord.gg/eCnqstVmHq) to arrange one.

**Which sims does it work with?** iRacing, Le Mans Ultimate, Assetto Corsa Competizione, Assetto
Corsa EVO, Assetto Corsa, Assetto Corsa Rally, DiRT Rally 2.0, F1 25, Wreckfest 2, RaceRoom, Automobilista 2
(with Project CARS 2) and rFactor 2. Clean Air finds the one you're running
by itself. iRacing and Le Mans Ultimate are fully supported; the rest are in early testing, and each widget's page says which sims it works in. The
[roadmap](../ROADMAP.md) says what's next.

**How do I set up Assetto Corsa Competizione?** Your own car works straight away. For the other cars,
go to **Setup → General → Assetto Corsa Competizione setup** in Clean Air: four short steps switch on ACC's
broadcasting connection once, a button opens the right folder, and the card tells you when Clean Air
is connected. Clean Air connects as a listener only and never changes anything in the game.

**How do I set up F1 25?** Switch on UDP telemetry in the game. The steps are in Clean Air under
**Setup → General**, on the F1 25 card.

**How do I set up DiRT Rally 2.0?** Start the game once and quit, so it makes its settings file. Then go to
**Setup → General → DiRT Rally 2.0 setup** in Clean Air and click **Switch on telemetry**. The card says what
it changes, saves a dated copy of the file first, and has an Undo. Start a stage and it tells you when telemetry
is coming in. If SimHub or another app already gets the game's telemetry, its line stays as it is, and the card shows how to
have that app pass the data on. You can also do it by hand: the steps are on the same card.

**How do I set up Wreckfest 2?** Drive one event and quit, so the game makes its settings file. Then go to
**Setup → General → Wreckfest 2 setup** in Clean Air and click **Switch on telemetry**. It adds Clean Air's
entry to the game's telemetry file, saves a dated copy first, and has an Undo. The steps by hand are on the same
card. SimHub and other apps keep working alongside it.

**Can I see Fahrenheit, mph, psi or gallons?** Yes. Pick **Metric** or **Imperial** under **Setup → General →
Units** and every widget follows. Speed and distance, tire pressure and fuel can each be set apart, and a widget can have a
unit of its own on its page.

**Does it work in VR?** Very early, pending beta test: your widgets in your headset through SteamVR
or OpenXR. Read the [VR page](vr.md) before you switch it on.

**Can I stream it in OBS?** Yes. Add any widget, or the whole Pit Wall, as a Browser Source from
OBS & stream tools → OBS sources in Clean Air, or from the widget's own page, where its address shows right under the name: see [Widgets in OBS](obs.md). For a whole broadcast laid out
for you, turn on [Broadcast](broadcast.md) on the same page.

**The Live Feed looks washed out or too dark.** Check your TV's HDMI range: set the TV and the
graphics driver both to Full, or both to Limited.

**Can I run it alongside SimHub or other overlays?** Yes. It only reads telemetry, so
it doesn't get in their way. If you use Clean Air's own spotter, turn the game's spotter off so
you don't hear two.

**Will it get me in trouble with my sim?** No. It only reads the telemetry each sim shares for
apps like this.

**Does it send anything online?** Yes, and all of it is optional. The **About & updates** page has one switch for the update check when the app starts, and one for the anonymous usage count. While the count is on, it sends:

- **When Clean Air opens and every 10 minutes while it's open:** a random number made up for your install, the app's version and whether you're on track, so I can see how many people use Clean Air and how many come back. The number isn't taken from your PC, your name or your sim account. It also downloads a tiny file from my GitHub page, which counts downloads.
- **Once a day, and again when it changes:** what's switched on in the app: which widgets, which of its built-in themes, the sims you drove that day, and whether you use things like the Pit Wall, OBS, VR and the race engineer and spotter, and how many profiles and extra walls you have.
- **Each time iRacing measures your tires in the pits:** that one tire reading: the sim, car, track and layout, the tire compound, wet or dry, the track temperature, whether the tires went on for a race start, the minutes, laps and distance on them, how hard you cornered and braked, lock-ups and wheelspin, the wear before and after, our own estimate of it and the app's version. It carries no name and no number for you or your install. I use these readings to improve the tire wear estimate in later versions, and they're sent whether you show the estimate or not. Replays and other drivers' cars are never sent.

Nothing personal is ever sent, only anonymous data. Cloudflare receives the count and the tire readings. It tells me which country the count comes from; your IP address isn't kept with either. The count is sent whether update checks are on or off. Turn it off and all three stop straight away, and it forgets the number.

If Clean Air crashes or freezes, it keeps a short report and asks you whether to send it, with your user name, PC name, folders and email taken out. Press **See what's sent** to read it first.

**My track map looks a bit off.** Drive one clean lap: Clean Air checks the built-in map against
your line and switches to yours if they disagree. For an exact map, record a few laps with Alt+L.

**Bug or idea?** Use **Report a problem** under Setup, About & updates,
[open an issue](https://github.com/cleanairhq/cleanairhq/issues) or tell me on Discord, and I'll
fix it. The log in `%APPDATA%\CleanAir\logs` helps a lot.

---

[Back to the README](../README.md)
