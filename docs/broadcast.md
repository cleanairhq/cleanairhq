# Broadcast

[Back to the README](../README.md)

<img src="images/broadcast.png" alt="The Open wheel broadcast template: a 20-car timing tower down the left, a fastest-lap banner, the name strip for the car on camera and a battle box along the bottom">

A whole TV-style broadcast in one OBS source, in early testing: a timing tower, a name strip for
the car on camera, a battle box and race news, laid out inside the safe area at the edges of the
picture. It has its own page under On stream and its own switch, apart from the Pit Wall and the OBS widgets.
- **Templates for your game.** Pick your game and you see the templates made for it, with only the
  pieces that game sends data for. For the games that share the whole field (iRacing, Le Mans Ultimate
  and Wreckfest 2): Open wheel, Endurance, Oval, Bottom bar, League, League night, Streamer, Head to
  head and Minimal. For your own car, in every game: Hot lap, Solo stream and, in Assetto Corsa Rally,
  Rally stage.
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
  or green screen behind it instead, if you'd rather. With the game behind it, pick Fit to show the
  whole picture or Fill to cover the window, cropped at the edges: an ultrawide game fills a 16:9
  broadcast with no bars. On a lighter PC, **Draws at** on the Screen tab draws it at 1440p, 1080p or 720p and
  your graphics card stretches it to fill. **Game picture handled by** picks the graphics card or the processor for the
  game behind the pieces. **Game frames** shows each new frame of the game as it comes, up to 60 or 120 a second. **Exposure**, **Contrast** and **Saturation** tune the game picture (lower Exposure brings back the highlights of an HDR game), and **Reset the picture** puts them back.
- **Show each part when you want:** the game behind the pieces, the pieces as a group, and any
  piece on a rule of its own, like the stream chat or your camera from the game's menus on.

## Race moments

Pieces can come on air for a moment in the race and go again on their own. Each piece's On air tab
picks its moment, how long it stays up and how long it waits first:

- **Before the start:** the race card for 15 seconds, then the grid, one page at a time, once through.
- **Caution:** a flag banner with the caution number and the laps to go, and the caution counter lit.
- **One to green:** the restart lineup, two by two in the order iRacing lines the field up behind
  the pace car.
- **Green, white and chequered:** a banner in the flag's colour for a few seconds.
- **Results:** the podium with each driver's picture and the fastest lap, then the full classification.

The **Race day** template has all of it, with a top bar of the leaders and the next cars' gaps across
the top. **Show now** and **Hide now** put any piece up or take it down by hand, from the Broadcast
page or a Stream Deck button, and the caution count can be set right if you join late. The page shows
what's on air right now and what's waiting for its moment.

<img src="images/widgets/bc-restart.png" width="420" alt="The restart lineup under a caution: the field two by two, row by row, with the double-file order from iRacing">

<img src="images/broadcast-streamer.png" alt="The Streamer broadcast template: a ten-car tower, who's on the radio up top, the stream chat with a highlighted Super Chat, the car on camera and its dash with gear, speed and revs">

## Phone streams (9:16)

<img src="images/broadcast-phone.png" width="560" alt="Left: the Phone race template on a phone stream, a top-eight tower, race news and a battle at the top and the car on camera as a card above the comments. Right: the Race engineer phone Pit Wall, standings, fuel, tyres, lap log, weather and the lap time stacked down the tall screen">

Both come at 1080 × 1920, for TikTok and other phone streams. The phone broadcast is the 9:16
switch at the top of the Broadcast page; the phone Pit Wall is a wall you add on the Pit Wall page.
- **Phone broadcast.** Eight templates: Phone race, Game in the middle, Phone battle and Phone
  minimal for the games that share the whole field; Cam and game and Cockpit for every game; Phone
  hot lap; and Phone rally stage in Assetto Corsa Rally. Text is bigger, and every piece stays
  clear of the phone app's header, side buttons and comments. The preview shades those parts.
- **Phone Pit Wall.** Your Pit Wall tiles stacked in rows that fill the tall screen, on dark
  slate, charcoal, black or see-through, with ten ready-made layouts across every game.
- **Its own window**, tall, for apps that capture a window, such as TikTok LIVE Studio. Pick
  where the game sits behind the pieces: filling the phone, across the middle or at the top.
- **On Camera as a card**, with the details under the name, for narrow screens.
- **In OBS**, add the phone source to a vertical canvas, such as the Aitum Vertical plugin's. The
  OBS sources tab has the steps and the addresses.

To run the broadcast live (cameras, drivers, replay, pieces on and off air, chat), use the **[Director](director.md)**.

---

[Back to the README](../README.md)
