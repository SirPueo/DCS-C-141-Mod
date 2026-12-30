# DCS Lockheed C-141 Starlifter
## Introduction
This mod adds three AI-flown Lockheed C-141 Starlifters to DCS World: the original C-141A, the stretched C-141B, and the C-141C with flares and missile warning sensors.

The C-141 was the US Air Force's first jet aircraft designed from the start to carry troops and cargo. It first flew on December 17, 1963, and 285 were built. It dropped paratroopers, supplied the war in Vietnam, brought prisoners of war home from Hanoi, and retired in 2006.

You place these aircraft in the Mission Editor like an IL-76. **They are AI only and can't be flown by players.**

**Current version: 0.11.1**

<img width="800" alt="C-141A in natural metal climbing out over Berlin" src="images/c-141a.jpg" />

## AI Usage Disclosure
This mod was made with generative AI. I used Claude, an AI model made by Anthropic, for all versions.

**Done by me (SirPueo):**
- The direction of the mod, including which variants, features and liveries to add and what to correct
- Testing in DCS World. Claude cannot run DCS, so it only checked files and rendered previews outside the game.
- Supplying reference photos and manuals, the Royal Hawaiian Navy roundel, and the liveries that the Hawaiian, Antegrian and Kolechian schemes are based on

**Made with Claude, at my direction:**
- **3D models:** all three aircraft, their damage and their wrecks
- **Textures and liveries:** all of the paint
- **Engine sounds:** generated for my DC-8 mod, not recorded
- **Unit files:** the flight, engine, damage, light, refueling and flare settings
- **Paint kit**
- **Test missions**
- **Documentation:** this readme

Claude worked from Lockheed's C-141A flight test report, C-141B handbooks, and photos. Where nothing was available it filled in the gaps, so treat small details as representative and not as accurate copies. The files in `Data` mark which numbers have a source and which are guesses.

## Features
- Three variants, each with its own 3D model
- 41 liveries, of which 4 come with the mod and 37 are in an optional pack
- A paint kit with layered GIMP files for making your own
- Boom refueling for the C-141B and C-141C, with a receptacle door that opens
- Chaff and flares on the C-141C
- Moving gear, flaps, control surfaces and spoilers, turning fans, and thrust reversers that open on landing
- Navigation, landing and taxi lights, flashing beacons, engine smoke and a visible flight crew
- Bullet holes, parts that break off, and a wreck for each aircraft
- Available to every present-day country in DCS
- 14 test missions on the free Caucasus map, and 3 more that show the liveries in the optional pack

## Install
1. Download the mod from the [Releases page](https://github.com/SirPueo/DCS-C-141-Mod/releases).

| File | Holds | Size |
| --- | --- | --- |
| `C-141_AI_v0.11.1.zip` | **Needed:** all three aircraft and the test missions | 189 MB |
| `C-141_AI_v0.11.1_liveries.zip` | Optional: 37 more liveries | 189 MB |
| `C-141_paint_kit.zip` | Optional: GIMP files for making liveries. This one does not go into the DCS folder | 63 MB |

2. Close DCS. If you have an older version, move out any liveries you added yourself, then delete its `C-141A` folder from `Mods\aircraft`.
3. Extract the mod into **C:\Users\Username\Saved Games\DCS**, then the livery pack into the same place. The `Mods` and `Missions` folders merge with the ones already there.
4. Check that this file exists: **C:\Users\Username\Saved Games\DCS\Mods\aircraft\C-141A\entry.lua**
5. Start DCS.

The folder is called `C-141A` but holds all three aircraft. The mod takes about 1 GB on disk, or 2 GB with the livery pack.

## Aircraft Overview
| | C-141A | C-141B | C-141C |
| --- | --- | --- | --- |
| Name in the Mission Editor | C-141A Starlifter | C-141B Starlifter | C-141C Starlifter |
| Task | Transport | Transport | Transport |
| Real aircraft in service | From 1965 | From 1979 | From the late 1990s to 2006 |
| Length | 145 ft (44.2 m) | 168 ft 4 in (51.3 m) | 168 ft 4 in (51.3 m) |
| Wingspan | 159 ft 11 in (48.7 m) | 159 ft 11 in (48.7 m) | 159 ft 11 in (48.7 m) |
| Empty weight | 132,606 lb (60,149 kg) | 148,120 lb (67,185 kg) | 148,120 lb (67,185 kg) |
| Maximum weight | 316,100 lb (143,381 kg) | 343,000 lb (155,585 kg) | 343,000 lb (155,585 kg) |
| Maximum fuel | 153,538 lb (69,644 kg) | 153,538 lb (69,644 kg) | 153,538 lb (69,644 kg) |
| Aerial refueling | No | Boom | Boom |
| Chaff and flares | No | No | 60 of each |

All three have four Pratt & Whitney TF33-P-7 engines with 20,250 lb of thrust each.

### C-141A
The original version. In August 1965 it made the first paratroop drop from a jet. Its cargo hold often filled up long before the aircraft reached its weight limit, which led to the C-141B.

<img width="800" alt="C-141A in natural metal just after takeoff" src="images/c-141a-takeoff.jpg" />

### C-141B
From 1977 to 1982, 270 C-141As were made 23 ft 4 in longer and got a boom receptacle on top of the fuselage.

<img width="800" alt="C-141B in European One camouflage on the runway" src="images/c-141b.jpg" />

<img width="800" alt="C-141B in European One camouflage over the sea" src="images/c-141b-flight.jpg" />

It takes fuel from any boom tanker, such as DCS's KC-135 or the KC-24A in my [DC-8 mod](https://github.com/SirPueo/DCS-DC-8-Mod). Give it the waypoint task Refueling, with a tanker nearby. If the Mission Editor does not offer that task, copy the aircraft from the mission "C-141B test 1".

<img width="800" alt="C-141B in the VIP livery taking fuel from a KC-24A" src="images/c-141b-refueling.jpg" />

<img width="800" alt="C-141B refueling from a KC-24A, seen from below" src="images/c-141b-refueling-2.jpg" />

### C-141C
Between 1997 and 2001, 63 aircraft got digital flight deck displays, GPS and other new systems. On the outside the C-141C differs from the C-141B in its paint, antennas, missile warning sensors and flare dispensers.

The best known one is 66-0177, the "Hanoi Taxi", which carried the first American prisoners of war out of Hanoi in February 1973 and made the last flight of any C-141 in 2006. Its livery comes with the mod.

<img width="800" alt="C-141C in the Kingdom of Hawaii Ferris livery dropping flares" src="images/c-141c-flares.jpg" />

<img width="800" alt="C-141C in the Kingdom of Hawaii Ferris livery" src="images/c-141c.jpg" />

<img width="800" alt="The real Hanoi Taxi flying over the National Museum of the US Air Force" src="https://upload.wikimedia.org/wikipedia/commons/9/93/Hanoi_Taxi_over_NMUSAF.jpg" />

*The real Hanoi Taxi over its future home, the National Museum of the US Air Force. Photo: [John Rossino, Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Hanoi_Taxi_over_NMUSAF.jpg), public domain*

<img width="800" alt="C-141C taxiing at night with its taxi lights on" src="images/c-141c-night.jpg" />

### Damage
Hits leave bullet holes and torn metal. The outer wings, engines, tailplane and fin can break off.

| Bullet holes | An engine torn off |
| --- | --- |
| <img width="400" alt="C-141A with bullet holes across its wing" src="images/damage-holes.jpg" /> | <img width="400" alt="C-141A falling away after losing an engine" src="images/damage-engine.jpg" /> |

## Liveries
| C-141A in MAC white and grey | C-141A as NASA 714 |
| --- | --- |
| <img width="400" alt="C-141A in MAC white and grey on the runway" src="images/c-141a-runway.jpg" /> | <img width="400" alt="C-141A in the NASA 714 Kuiper Airborne Observatory livery at dusk" src="images/livery-nasa-714.jpg" /> |

| Aircraft | With the mod | In the optional pack |
| --- | --- | --- |
| C-141A | MAC white and grey | First prototype (1963), natural metal (1966), Apollo 11 (1969), Operation Homecoming (1973), tan test scheme (1978), NASA 714 Kuiper Airborne Observatory (about 1990, and 1995), Edwards flight test (1997), United Nations, Generic grey, Generic white, Antegria, Kolechia, United Federation, Kingdom of Hawaii (grey, Ferris) |
| C-141B | MAC white and grey | Norton (1984), European One Charleston (1986) and Memphis (1993), VIP transport (1992), AMC grey McGuire (1995), Charleston (1996) and McChord (1998), Royal Air Force, Generic grey, Generic white, United Federation, Kingdom of Hawaii (grey, Ferris) |
| C-141C | AFRC grey March, Hanoi Taxi (2005) | Mississippi (2002), Wright-Patterson, Andrews and Memphis (2003), Generic grey, Generic white, Kingdom of Hawaii (grey, Ferris) |

- The dated liveries follow real aircraft. Some unit badges and tail markings are simplified or guessed.
- The Royal Air Force and the United Nations never flew the C-141. Those liveries are fictional.
- The Kingdom of Hawaii is fictional. Antegria, Kolechia and the United Federation come from the game *Papers, Please*.
- NASA's telescope door is only painted on.
- Every country can use every livery.

### Paint Kit
`C-141_paint_kit.zip` has layered GIMP files, maps of the textures, and a livery folder for each variant that you can fill with your own pictures. Start with the readme inside. Keep a copy of your liveries outside the mod folder, because updating the mod deletes them.

## Test Missions
The missions are in **C:\Users\Username\Saved Games\DCS\Missions**. Start one and press F2 to watch.

| Missions | What they show |
| --- | --- |
| C-141A test 1 to 8 | Level flight, landing, circuit, climb, full fuel takeoff, landings by weight, damage, wrecks |
| C-141B test 1 to 4 | Refueling from a straight and a turning tanker, circuit, full fuel takeoff |
| C-141C test 1 | Flares against shoulder-launched missiles |
| C-141 lights at night | Night takeoff and landings of all three |
| C-141A, C-141B and C-141C liveries | The optional pack's liveries side by side (come with that pack) |

## DCS-isms
- AI opens the spoilers fully in the descent, more than the real aircraft would.
- AI decides when each light comes on, and may never use the formation lights.
- Approach speeds are about 10 to 15 knots above the real ones.

## Missing Features
- Flyable version with a cockpit
- Moving cargo ramp. It is in the model, but nothing opens it yet.
- Paratroopers and cargo drops

## References and Credits
- Lockheed-Georgia, [*An Analysis of Flight Test Data on the C-141A Aircraft*](https://ntrs.nasa.gov/citations/19700022602), NASA CR-1558
- C-141B maintenance handbook and aircraft systems study book
- [c141heaven.info](https://c141heaven.info/), for photos and training material
- [Rob Robinette's C-141 pilot study guide](https://robrobinette.com/C-141/dash2_performance.htm)
- [National Museum of the US Air Force: Hanoi Taxi](https://www.nationalmuseum.af.mil/Visit/Museum-Exhibits/Fact-Sheets/Display/Article/196748/lockheed-c-141c-starlifter-hanoi-taxi)
- [Lockheed C-141 Starlifter on Wikipedia](https://en.wikipedia.org/wiki/Lockheed_C-141_Starlifter)
- [DCS-EFM-Project](https://github.com/brucebravehart/DCS-EFM-Project) (MIT License), used for Lua patterns and the test mission format
- [flag-icons](https://github.com/lipis/flag-icons) (MIT License), used for the United Nations emblem

`LICENSES.txt` in the mod and `LICENSES_liveries.txt` in the livery pack have the details. The models were exported with Eagle Dynamics' Blender exporter, whose license allows non-commercial use only.
