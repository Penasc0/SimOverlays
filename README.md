<div align="center">

<img src="images/logo.png" width="96" alt="SimOverlays logo">

# SimOverlays

**Telemetry and overlays for Le Mans Ultimate and iRacing**

[![Version](https://img.shields.io/github/v/release/Penasc0/SimOverlays?label=version&color=22C77A)](https://github.com/Penasc0/SimOverlays/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Penasc0/SimOverlays/SimOverlays-Setup.exe?label=downloads&color=22C77A)](https://github.com/Penasc0/SimOverlays/releases/latest)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-3A8DFF)

### [⬇ Download for Windows](https://github.com/Penasc0/SimOverlays/releases/latest/download/SimOverlays-Setup.exe)

<img src="images/hero.gif" width="900" alt="Overlays over a simple drawing of a track: standings, relative, track map, radar, delta and inputs">

<sub>All the pictures on this page use the demo mode of the app. The track is a drawing, not a game.</sub>

</div>

## Why SimOverlays

- 🏁 **20 overlays** for racing, the car, driving and coaching
- 🏎️ **Two skins:** the look of the app, or one like the HUD of Le Mans Ultimate
- 🎨 **Yours to change:** position, size, colours, font and options of each overlay
- 🔀 **A layout for each session:** Practice, Qualifying, Race and Endurance, changed by itself
- 📈 **Lap telemetry:** compare two laps and see where the time goes, corner by corner
- 🚦 **Made for multiclass:** every class with its own colour and its own standings
- 🌗 **Dark or light window,** or the same as Windows
- 🔄 **Updates itself,** never while you are driving
- 🔒 **Nothing is installed in the games.** The app only reads the data they publish, and your laps stay on your computer

## Install

1. [Download the installer](https://github.com/Penasc0/SimOverlays/releases/latest/download/SimOverlays-Setup.exe) and run it. It needs 64-bit Windows 10 or 11, and no administrator rights.
2. Windows may say that it does not know the publisher, because the installer has no paid digital signature. Choose **More info**, then **Run anyway**.
3. Run the game in **borderless** or windowed mode. Exclusive full screen cannot show overlays.

From then on, new versions arrive by themselves. The app tells you when one is ready: choose **Restart and update**, or **Later**.

## First steps

1. Turn on the overlays you want, on the **Overlays** page.
2. Click **Edit positions**, drag them where you like, and pull the bottom right corner to change the size.
3. Click **Lock positions** and go on track. The overlays hide by themselves in the garage.

No game open? **Show with demo data** shows them right away.

| Shortcut | |
|---|---|
| `Ctrl` + `Shift` + `F9` | Show or hide the overlays |
| `Ctrl` + `Shift` + `F10` | Edit or lock the positions |

## The overlays

### 🏁 Race

Standings by class, Relative, Overtake Alert, Weather and Forecast.

<img src="images/race.png" width="900" alt="Standings, relative, overtake alert, weather and forecast">

Track Map with every car in the colour of its class, and a Radar for the cars beside you.

<img src="images/map-radar.png" width="600" alt="Track map and radar">

### 🔧 Car

A fuel calculator that says what to add at the stop (virtual energy too, for the LMU cars that use it), tyre temperature, pressure and wear, and damage.

<img src="images/car.png" width="820" alt="Fuel calculator, tyres and damage">

### 🎮 Driving

Pedals, steering, gear, speed and revolutions, with three wheels to choose from. There are also a Speed Trace, a Delta Bar and the Delta Sectors.

<img src="images/input.gif" width="520" alt="Input Telemetry with the GT, Formula and round wheels">

### 🎯 Coaching

Compare yourself live with a reference lap: when to brake, your pedals, speed, gear and line, and a tip after each corner.

<img src="images/coaching.gif" width="820" alt="Brake indicator, input comparison, speed comparison, line comparison, sectors and corner analysis">

## Two skins

The pictures above show the original skin. The **Le Mans Ultimate** skin looks like the game's own HUD: square dark panels, the class colours of the game, a white track map, a round gauge with gear, speed, revolutions and pedals, and full bars for fuel and energy.

<img src="images/skin-lmu.png" width="900" alt="The same overlays with the Le Mans Ultimate skin">

Choose it in **Appearance → Skin**. Each skin keeps its own colours and font, and changing it does not move or resize your overlays. It works in both simulators.

## The app

**Every overlay has its own options,** with a live preview.

<img src="images/app-overlays.png" width="820" alt="Overlays page">

**Dark or light.** The sun or moon beside **Edit positions** switches the window. In **Settings → App** it can also follow Windows.

<img src="images/app-light.png" width="820" alt="The same page in the light window">

**Lap telemetry.** Every complete lap is saved. Pick two, and see the time gained or lost in each corner. Laps can be exported and shared with friends.

<img src="images/app-telemetry.png" width="820" alt="Telemetry page">

<details>
<summary><b>More pictures</b></summary>
<br>

**Screen view:** arrange the overlays without opening the game.

<img src="images/app-screen.png" width="820" alt="Screen view">

**Appearance:** the two skins, ready-made themes, or your own colours and font.

<img src="images/app-look.png" width="820" alt="Appearance page">

</details>

## What works in each simulator

| | Le Mans Ultimate | iRacing |
|---|:---:|:---:|
| Standings, Relative, Overtake Alert | ✅ | ✅ |
| Track Map | ✅ from the game | ✅ drawn as you drive |
| Radar | ✅ | ✅ simplified |
| Fuel, Damage, Weather | ✅ | ✅ |
| Virtual energy | ✅ | – |
| Tyres | ✅ live | values of the last stop |
| Inputs, Delta, Sectors, Brake Indicator, Corner Analysis | ✅ | ✅ |
| Forecast | ✅ | – |
| Line Comparison | ✅ | – |
| Penalties | ✅ | ✅ |
| Country flags | online, when the game gives the country | ✅ |
| Licence, safety rating, iRating | – | ✅ |

iRacing support has had less testing on track than Le Mans Ultimate. If something looks wrong, please say so.

## Questions

<details>
<summary><b>The overlays do not appear</b></summary>
<br>
Check that the game is in borderless or windowed mode, that <b>Overlays in game</b> is on, and that you are on track, not in the garage.
</details>

<details>
<summary><b>The game stutters</b></summary>
<br>
The graphics card needs some room. Limit the frame rate of the game, lower MSAA, lower <b>Updates per second</b> in Settings, and turn off the overlays you do not use.
</details>

<details>
<summary><b>I closed the window. Is it still running?</b></summary>
<br>
Yes, beside the clock, so that the overlays go on. Right click the icon and choose <b>Exit</b> to close it. This can be changed in Settings.
</details>

<details>
<summary><b>Where are my laps and settings?</b></summary>
<br>
In <code>%LOCALAPPDATA%\SimOverlays</code>. They stay when the app is updated or removed, unless you ask to delete them.
</details>

<details>
<summary><b>What does the app send to the internet?</b></summary>
<br>
Nothing about you. It only downloads two files from this page, to see whether there is a new version. <b>Update automatically</b>, in Settings, turns that off.
</details>

## Found a problem?

[Open an issue](https://github.com/Penasc0/SimOverlays/issues) and say which simulator, which car and what you saw. A picture helps a lot.

---

<sub>An independent project, not affiliated with or endorsed by the makers of Le Mans Ultimate or iRacing. Names of games, cars and brands belong to their owners. The country flags are from <a href="https://github.com/lipis/flag-icons">flag-icons</a> (MIT) and the font is <a href="https://github.com/googlefonts/rubik">Rubik</a> (OFL).</sub>
