# SR20 Realism Mod

**A Cirrus SR20 G6 (Perspective+) for Microsoft Flight Simulator 2024**, built by a pilot who flies a real one. It turns
the sim's own SR22T into an SR20 with the POH's engine, weights, fuel and systems, and makes the avionics behave like
the real Perspective+: TAWS-B, SurfaceWatch, ESP, a working circuit breaker panel, and an Instructor Station for
failures and approach practice.

![The SR20 lined up on the runway, SurfaceWatch on the PFD and SafeTaxi on the MFD](docs/img/cockpit-surfacewatch.jpg)

**[Download the latest version](https://github.com/wazooda/SR20-Realism-Mod/releases/latest)** ·
**[User manual](https://wazooda.github.io/SR20-Realism-Mod/)** ·
**[Video](https://youtu.be/H8mZQf73w0s)**

## From the Author

I made this solely for myself to get as close to my actual SR20 G6 for the original purpose of trying to achieve as
close a parity to my aircraft for training purposes. It ended up taking on a bit of a life of its own once my IRL
airplane was struck on the ramp last month while parked (a Citation 550 taxied into it taking out the pitot tube and
the aileron) thus grounding me until the New Year. So I decided to expand the project to an approach and failure
generator to keep my IFR skill sharp and a way to test my ability to diagnose failures. Then I decided to make the
stock Perspective+ work almost EXACTLY like my aircraft by adding TAWS-B and Surfacewatch. And then Electronic
Stability Control. And then Obstacle databases for TAWS-B. And then REAL taxiways loaded from online. And
then.........

**What this is NOT:** A completely accurate flight model. The truth is, no sim aircraft flies like the real thing, but
the SR22T is SO off the mark for my SR20 that it was distracting to me. I did a bunch of flight testing with the POH
numbers as the basis.... and it's good enough for my purposes... but maybe not yours. Also, besides the upgrades to
the avionics, there are NO cosmetic enhancements. I use the stock SR22T and then I pretend I don't see the anti-ice,
oxygen or weird placarding. I got over it quickly. However, if any artists out there want to take it on, I'd love to
assist!

Hope you get some use out of it. And if you have a RealSimGear Cirrus yoke, I did my best to simulate the forces to
override the autopilot manually and how ESP takes over the yoke if you are outside the limits.

Enjoy!

Wazooda
## Contents

- [What's new in 1.1.0](#whats-new-in-110)
- [Requirements](#requirements)
- [Install](#install)
- [Documentation](#documentation)
- [Features](#features)
- [SR20 Companion](#sr20-companion)
- [Known limitations](#known-limitations)
- [Version history](#version-history)
- [Questions and problems](#questions-and-problems)
- [Licence and credits](#licence-and-credits)

## What's new in 1.1.0

- **Traffic advisories with voice** for the GTX 345 (ADS-B In): "Traffic" with clock position, relative altitude and
  distance, the TRAFFIC annunciation on the PFD and the Perspective+ traffic page on the MFD. The XPONDER breaker
  takes the traffic away.
- **PFD failure handled as in the aircraft:** the standby instruments and the MFD's air data and attitude keep working,
  the autopilot reverts to ROL / PIT and stays on, and the MFD shows the PFD's flight instruments (attitude, tapes,
  HSI, autopilot status, alerts, synthetic vision, softkeys and the flight plan windows).
- **Direct-To and flight plan:** MENU in the Direct-To window (Cancel Direct-To NAV, Clear Vertical Constraints), VNV
  Direct-To, an altitude field in the Direct-To window, waypoint lists (flight plan, nearest, recent, user) from the
  small FMS knob, a confirmation before Delete Flight Plan, and the ALT SEL knob stops at the BARO minimums.
- **SurfaceWatch:** takeoff alerts need engine power, not just the power lever. SafeTaxi no longer draws the short
  stubs into parking spots.
- **Fixes:** an AHRS / ADC failure also fails the airspeed tape; one stuck circuit breaker no longer stops the others;
  the RealSimGear yoke helper no longer pauses the sim after a long sim stall; the iPad answer after "Send to SR20".
- 56 airport maps included (was 50).

Upgrading from 1.0.x: close the sim and run the new installer over the old one.

## Requirements

- Microsoft Flight Simulator 2024 with the stock Cirrus SR22T (tested on Steam, sim version 1.9.24.0)
- Windows, for the SR20 Companion (optional, recommended): the small helper program that supplies terrain, airport
  maps and the iPad link
- Navigraph charts are optional and need their own install and subscription

## Install

Download from the **[latest release](https://github.com/wazooda/SR20-Realism-Mod/releases/latest)**:
`SR20RealismMod-<version>-installer.zip` (recommended) or `SR20RealismMod-<version>-manual.zip` (the same mod, for
installing by hand). Also on flightsim.to (search for "SR20 Realism Mod").

### Installer (recommended)
1. Close Microsoft Flight Simulator 2024. The installer won't run while the sim is open.
2. Run **SR20RealismMod-Setup-1.1.0.exe**. It installs for your Windows user only and needs no administrator rights.
3. The installer finds the sim's **Community2024** folder for you, for the Steam or Microsoft Store version (it reads
   the sim's UserCfg.opt). Use Browse to choose another folder. It refuses the old **Community** folder, because the sim
   treats packages there as MSFS 2020 add-ons and ignores this aircraft.
4. Components:
   - **SR20 aircraft** (required)
   - **SR20 Companion** (recommended): TAWS, glide ring, airport maps, iPad link, yoke feel
5. Options:
   - Start the Companion with Windows (on)
   - Start it now (on)
   - RealSimGear Cirrus yoke force feel (on; only matters if you have that yoke)
   - Open the iPad setup page at the end (off)
6. Start the sim and select the Cirrus SR20. The Instructor Station and Circuit Breakers panels appear in the sim's
   toolbar.

**Windows warnings.** The installer is not code-signed. Windows SmartScreen may say "Windows protected your PC": click
**More info**, then **Run anyway**. On PCs with Smart App Control or a company policy it may be blocked outright; use
the manual install then, or install on a PC without that block.

**Upgrade.** Run the new installer over the old one; it stops the Companion for you. Your terrain cache and iPad
pairing are kept; airport maps made on demand are made again the next time you fly there.

**Uninstall.** Windows Settings > Apps > Installed apps > SR20 Realism Mod > Uninstall. It stops the Companion, removes
the aircraft, the program and its shortcuts, and asks before deleting the terrain cache, logs and iPad pairing.

### Manual install (zip)
1. Close the sim.
2. Copy the folder **paulw-aircraft-sr20** into your **Community2024** folder (not Community: the sim treats
   packages there as MSFS 2020 add-ons). Steam: %APPDATA%\Microsoft Flight Simulator 2024\Packages\Community2024;
   Microsoft Store: %LOCALAPPDATA%\Packages\Microsoft.Limitless_8wekyb3d8bbwe\LocalCache\Packages\Community2024.
3. Copy the **SR20Companion** folder anywhere (for example C:\Games\SR20Companion) and run SR20Companion.exe before
   starting the sim. To start it with Windows, put a shortcut to it in your Startup folder (Win+R, shell:startup).
   If Windows SmartScreen warns about an unknown program: More info, Run anyway.
4. Start the sim and select the Cirrus SR20.

### iPad / ForeFlight setup (optional, once per iPad)
The iPad and the PC must be on the same home Wi-Fi, with the SR20 Companion running.
1. On the PC, open the setup page: right-click the Companion's tray icon > iPad setup (or open
   http://127.0.0.1:47822/setup in a browser).
2. On the iPad, open the **Camera** app and point it at code 1. Tap the link, then **Add Shortcut**.
3. Point the Camera at code 2. Tap the link, then **Connect**, then **Allow**. The iPad shows "SR20 is set up".
4. To send a plan: in ForeFlight, Share FPL File > **Send to SR20**. Press ENT on the MFD when the pop-up appears.

If Windows asks "Allow public and private networks to access this app?": click Show more, leave only Private networks
ticked, then Allow. The setup page
checks the Windows firewall and your network type for you and offers a one-click fix.

**Windows Defender.** Windows Defender may block the download as **Trojan:Script/Wacatac.H!ml**. This is a false positive: an automatic
machine-learning guess that often hits unsigned apps built with PyInstaller, like the SR20 Companion. Every file in the
zip scans clean, and it has been reported to Microsoft. Until Microsoft clears it, either wait a few days and download
again, or open **Windows Security > Virus & threat protection > Protection history**, select the entry for this file
and choose **Actions > Allow on device**.

Full steps with pictures: [Installing and first flight](https://wazooda.github.io/SR20-Realism-Mod/install.html).

## Documentation

The **[user manual](https://wazooda.github.io/SR20-Realism-Mod/)** covers every feature and how to turn it on and off:

| Chapter | What it covers |
|---|---|
| [Overview](https://wazooda.github.io/SR20-Realism-Mod/) | What the mod is, what is in this version |
| [Installing and first flight](https://wazooda.github.io/SR20-Realism-Mod/install.html) | Installer, manual install, upgrade, uninstall, first start |
| [Aircraft and systems](https://wazooda.github.io/SR20-Realism-Mod/aircraft-systems.html) | Engine, fuel, electrical system, circuit breakers, CAS alerts, PFD failure and the Display Backup view |
| [Terrain, surface and protection systems](https://wazooda.github.io/SR20-Realism-Mod/safety-systems.html) | TAWS-B, obstacles, SurfaceWatch and SafeTaxi, traffic advisories, ESP, voice alerts, glide ring |
| [Autopilot, flight plan and connected devices](https://wazooda.github.io/SR20-Realism-Mod/autopilot-fms.html) | GFC 700 behaviour, speed protection, go-around, flight plan and Direct-To, iPad / ForeFlight, RealSimGear yoke |
| [Instructor Station](https://wazooda.github.io/SR20-Realism-Mod/instructor-station.html) | Failures, scoring and approach setup |
| [The SR20 Companion and troubleshooting](https://wazooda.github.io/SR20-Realism-Mod/companion-troubleshooting.html) | The SR20 Companion, iPad / ForeFlight link, common problems, known limitations |

## Features

**◆** needs the SR20 Companion running beside the sim.

### Aircraft and flight model
- SR20 identity, weights, 3,150 lb limits, CG envelope, reference speeds and EFB performance tables, from the POH
- V-speed bugs: Vr 71, Vx 81, Vy 96, Glide 100
- Stall behaviour: a coordinated stall mushes with the wings held nearly level
- Free-castering nosewheel

### Engine
- Lycoming IO-390-C3B6, 215 hp at 2,700 RPM, naturally aspirated, 74 in three-blade Hartzell propeller
- SR20 engine computer in place of the SR22T's, with the single-lever governor (2,500 RPM in cruise, 2,700 at full power)
- Power calibrated against the POH at sea level and altitude
- EGT and CHT with a leaning curve shaped to the POH, best power rich of peak
- Percent power from MAP, RPM, pressure altitude and OAT
- Idle, fuel flow and manifold pressure tuned to the POH

### Fuel
- 56 gal usable, shown in usable gallons, so an empty tank reads 0.0 and FUEL LOW LEFT / RIGHT can fire
- SR20 fuel page and EIS fuel tapes for 28 gal tanks
- Fuel range ring on the navigation map (off by default; turn it on in Map Settings)

### Engine and system displays
- Four-cylinder CHT and EGT, no TIT
- Engine page laid out from photographs of a real SR20 G6, with SR20 dial ranges and a 1,000-1,600 °F EGT scale
- Cyan Target Fuel Flow below 75 % power
- SR20 Weight & Balance page
- Reversionary strip with four cylinders, no TIT, Oxygen or Anti-Ice

### CAS alerts and messages
- SR20 rules from the POH: fuel imbalance and low fuel, CHT, oil pressure, RPM, flap overspeed, alternator and battery
- STALL CAS follows the stall warning switch
- PITOT HEAT FAIL, SFC WATCH INHIB, TIMER EXPIRD and fan failure messages
- Autopilot advisories: ALTITUDE SEL, COURSE SELECT, VNAV ALT SEL and VNAV NOT ARMED
- LOW ALT annunciation on approach when TAWS is inhibited
- SR22T-only alerts removed: TKS, TIT, MAN PRESSURE, EXIT ICING and FUEL FLOW

### Electrical system
- Rewired to the SR20 design: 12 buses, with BAT 2 on ESS BUS 1
- Modelled M1, M2 and ESS bus voltages, with regulator setpoints, diode drops and battery sag
- On batteries alone, BAT 2 carries only the ESS buses, so after a dual alternator failure the PFD stays on when BAT 1
  is flat
- Air-conditioning load and correct alternator amps
- Boost pump: aft PRIME returns to forward BOOST

### Equipment removed
- Yaw damper
- ADF, DME and their softkeys
- MFD Weather Radar page
- Anti-ice and oxygen panels and softkeys

### Checklists
- Cirrus SR20 checklist (38412-102 Rev C), all six groups, including CAS annunciations and performance data

### G1000 and autopilot behaviour
- Go-around: TO/GA in the air keeps the autopilot engaged at 7° pitch; one NAV press then flies the missed approach
- LVL key: autopilot on, lateral and vertical LEVEL, armed modes cleared
- Direct-To from present position flies a great-circle line
- Activate Missed Approach selectable past the FAF
- Approach Load? works with an empty or Direct-To-only flight plan
- Heading bug sync mode
- VPTH acknowledgement before a descent captures
- PFD navigation status messages: turn, Next DTK, hold entry, arriving and top of descent
- Altitude alerting chime and "Altitude" voice when flying into or out of the selected altitude band
- Keypad-entered minimums reach the sim
- MFD HOME key always opens the Navigation Map
- Stabilized Approach alerts behave on the ground and below 200 ft AGL
- Direct-To window: MENU (Cancel Direct-To NAV, Clear Vertical Constraints), an altitude field, and VNV Direct-To
- Waypoint lists (flight plan, nearest, recent, user) from the small FMS knob
- Delete Flight Plan asks for confirmation; the ALT SEL knob stops at the BARO minimums
- PFD failure: autopilot reverts to ROL / PIT and stays on; the MFD shows the flight instruments

### Traffic (GTX 345, ADS-B In)
- Traffic advisories spoken: "Traffic", clock position, relative altitude and distance
- TRAFFIC annunciation on the PFD and traffic on the inset map
- Perspective+ traffic page on the MFD with ADS-B On / Off in the page menu
- Traffic needs the XPONDER breaker

### TAWS-B terrain and obstacle awareness ◆
- Excessive Descent Rate, Negative Climb Rate, Premature Descent and 500 ft callouts
- Forward-Looking Terrain Avoidance on real terrain data, with sidestep-aware approach handling near the runway
- Obstacle alerts (Reduced Obstacle Clearance and Imminent Obstacle Impact) with their voice phrases
- Map - TAWS-B page with pop-up, Inhibit and Checklist softkeys, and TAWS FAIL and N/A states
- Potential impact areas on the maps and shaded on the PFD synthetic vision
- Terrain auto-range on the navigation maps during an alert
- Self-test and voice alerts by priority

### Obstacles
- FAA Digital Obstacle File on the MFD and PFD maps: 196,090 US obstacles 200 ft AGL and over, no Companion needed
- Tower and wind turbine symbols on the PFD synthetic vision
- Point Obstacle on/off and range settings

### SurfaceWatch and SafeTaxi
- PFD Information Box with ON, APPROACHING and CROSSING rows and distances
- On final between parallel runways, the box picks the runway you are lined up with and holds it steady
- Takeoff and landing alerts with banner and voice: Check Runway, Runway Too Short and Taxiway
- Runway Too Short judged on the runway remaining where the takeoff roll starts, so intersection departures work
- Sidesteps to a parallel runway don't trigger a false Taxiway alert
- FPL - SurfaceWatch Setup page with an airport diagram; required distances reset each flight
- SurfaceWatch Inhibit on Aux - System Setup 1
- SafeTaxi on the MFD maps: taxiways, identifiers, hold-short lines, ILS holds and the selected runway with chevrons
- Selected runway outlined on the PFD synthetic vision
- Taxiway names corrected from OpenStreetMap, with the sim's name in brackets where it differs
- 56 airport maps included; any other airport on demand ◆

### Electronic Stability and Protection (ESP)
- Roll, pitch, overspeed and low-speed protection with auto-LVL, using the GFC 700 supplement's numbers
- PFD roll limit cues
- ESP OFF, DEGRADE and FAIL advisories
- AUX - System Setup 2 page

### GFC 700 speed protection
- MAXSPD: holds Vne 201 KIAS on the autopilot or flight director
- MINSPD box by flap setting, with the Airspeed voice
- Underspeed protection in altitude-critical and other modes, with UNDERSPEED PROTECT ACTIVE, the warning CAS and the
  armed FMA overlay

### Autopilot disconnect
- Yellow flash for a manual disconnect, red and white for an automatic one
- MEPT switch disconnects the autopilot

### Voice alerts
- Minimums, Engaging Autopilot, Altitude, Airspeed, Timer Expired and Vertical Track
- Stabilized Approach: Course, Glidepath, Glideslope, Flaps, Tailwind, Crosswind and Baro
- "Six hundred" callout after takeoff
- TAWS terrain and obstacle phrases and system status
- Traffic advisories

### Glide range ring ◆
- Wind-corrected glide range over real terrain on the MFD navigation map and the PFD inset
- The fuel range ring (see Fuel) can be shown alongside it

### Circuit breakers
- Toolbar panel with the full POH breaker layout, acting on the real circuits
- Pulled breakers have real effects: PFD feeds, ESSENTIAL POWER, blanked engine and fuel displays, AHRS and ADC
  failures, fan failure advisories

### Instructor Station: failures and scoring
- Electrical and engine failures armed by phase, as a surprise, for practice, or drawn at random with the result hidden
- Scenarios for run-up, takeoff, approach, go-around and rollout
- Checklist remedies that may fix a failure, fix it for a while, or not fix it
- Scoring on recognition, POH procedure, timing and aircraft control, with a debrief and a Scores page

### Instructor Station: approach setup
- Choose an airport, an approach, a starting position and weather; the aircraft is placed, stabilized and paused, ready
  to fly
- Start from the ramp, from vectors to final, or from any fix of the approach
- Keep, live, overcast or random weather, optionally hidden, with wind
- USE MY FLIGHT PLAN sets up the approach loaded on the PROC page without changing the G1000
- Nav source, altimeters and autopilot set for you, with a terrain check ◆ and a FLY countdown
- Failures can be armed for the same run

### iPad and ForeFlight ◆
- Send a route from ForeFlight to the G1000 over your home Wi-Fi, as FlightStream does in the airplane: Share FPL File >
  Send to SR20, then the pending-plan pop-up, preview page and activate on the MFD; your current plan comes back if
  the load fails
- One-minute setup by scanning two QR codes; no accounts, no extra apps, nothing typed
- Moving map on ForeFlight from the sim

### RealSimGear Cirrus yoke ◆
- Trim-following centring, loose or stiff with the autopilot, and an override break-out that disconnects the autopilot
- ESP push, motor temperature watch and freeze detection

### Navigraph charts
- The Navigraph plugin's Full SCN softkey shows charts full screen (requires Navigraph)

## SR20 Companion

One small Windows program, with no window of its own, that runs beside the sim. It powers the features marked ◆:
TAWS-B terrain alerts, the glide range ring, airport maps for any airport, the iPad / ForeFlight link and the
RealSimGear yoke feel. A tray icon shows its status (green / amber / red); right-click it for the iPad setup, Start with
Windows, Restart all, the log folder and Quit. Without it the aircraft and everything else still work; TAWS then shows
TAWS FAIL or N/A. The source code is public on GitHub: https://github.com/wazooda/SR20-Companion.

### What the Companion does on your network and PC
- Local web services for the aircraft on 127.0.0.1 (this PC only), ports 47820, 47821 and 47822
- For the iPad link only: a listener on your home network on TCP port 47823, and UDP port 63093 (ForeFlight's
  discovery of the moving map)
- Watches your Downloads folder for ForeFlight*.fpl flight plan files
- Downloads free terrain tiles (Copernicus DEM, hosted on Amazon Web Services) as you fly and caches them on your PC
- Downloads taxiway names from OpenStreetMap for airport maps made on demand
- If Windows asks "Allow public and private networks to access this app?": click **Show more**, leave only **Private
  networks** ticked (untick Public), then Allow. Only the iPad link uses it, and only on your home network

## Known limitations

- Tested on the Steam version of MSFS 2024 (sim version 1.9.24.0). The Microsoft Store version should work but has not
  been tested.
- The exterior is the stock SR22T model; there are no SR20 exterior textures
- New terrain needs an internet connection the first time you fly somewhere
- A sim update can require an update of this mod, because the avionics build on the stock plugin code
- Obstacle data covers the US only (FAA Digital Obstacle File, current as of 10/31/26)
- Reloading the PFD or MFD in flight can break the CDI or drop autopilot modes; restart the flight instead
- A traffic advisory can come earlier than the Pilot's Guide thresholds (one was heard at 8 NM); under investigation
- With the PFD failed there is no inset map and no traffic or SurfaceWatch alerting on the MFD, and the red DISPLAY
  BACKUP button in the cockpit does nothing
- Not built yet: along track offsets, the MSL / AGL choice for an airport altitude, and VNV to a Direct-To waypoint
  outside the flight plan
- Not included: the full Pilot's Guide SurfaceWatch Setup page behaviour, and panel-to-iPad flight plan transfer

## Version history

### 1.1.0
Traffic advisories with voice (GTX 345), PFD failure handling with the flight instruments on the MFD, Direct-To and
flight plan additions, SurfaceWatch takeoff power check, 56 airport maps. Details under
[What's new in 1.1.0](#whats-new-in-110).

### 1.0.1
- MFD fuel page Full / Tabs softkeys now set the SR20's usable fuel, 56 / 26 gal (POH §7 p.7-39), instead of the stock
  SR22T's 92 / 60.

### 1.0.0
- First release

## Questions and problems

Open an [issue](https://github.com/wazooda/SR20-Realism-Mod/issues) or comment on the flightsim.to page. Please say which
sim version (Steam or Microsoft Store) you use and what you were doing when the problem appeared. The
[troubleshooting chapter](https://wazooda.github.io/SR20-Realism-Mod/companion-troubleshooting.html) covers the common
ones.

## Licence and credits

- Aircraft package: CC BY-NC 4.0 for the parts made for this mod. The base aircraft, 3D model and G1000 NXi avionics
  are the stock MSFS 2024 Cirrus SR22T by Microsoft, Asobo and Working Title; the mod's avionics files are modified
  copies of its plugins, and the mod needs the stock aircraft installed.
- SR20 Companion: AGPL-3.0, source at [wazooda/SR20-Companion](https://github.com/wazooda/SR20-Companion).
- Manual text and screenshots: CC BY-NC 4.0.
- Terrain: Copernicus DEM GLO-90 (© DLR e.V. / Airbus Defence and Space, provided under COPERNICUS by the EU and ESA).
  Obstacles: FAA Digital Obstacle File. Taxiway names: © OpenStreetMap contributors (ODbL).

Not affiliated with or endorsed by Cirrus Aircraft, Garmin, ForeFlight, RealSimGear, Microsoft or Asobo. For flight
simulation only, not for real-world flight training.
