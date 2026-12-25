# Nordic Lightbar Pack | Updated V2 (V14)

Scandinavian-inspired warning and position lighting for Dirt Town, designed to give construction machinery and service vehicles a more realistic and professional appearance.

**[Download on Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3862203735)** · **[Download V14 developer source](Nordic_Lightbar_Source_V14.zip)**

V14 is the Workshop Updated V2 equipment release. The original [V11 developer kit](archive/Nordic_Lightbar_Source_V11.zip) remains available for reference.

## Features

- Low-profile amber LED lightbars with eight independent lighting channels.
- Illuminated lightbar end caps.
- Roof perimeter bows and compact LED strobe modules.
- Vehicle-specific lighting installations.
- 18 configurable flash patterns, including Auto / Random.
- Five bow and position modes.
- 15 quick-select lighting profiles on the five drivable machines.
- Individual vehicle lighting settings.
- Additional work-light and reverse-light details, independent module/bow patterns, day/night optics, reverse warning and saved settings.
- Revised wheel-loader light brackets and LGF sign, revised dozer grille warning lights and construction-vehicle antennas.
- Service pickup with toolboxes, fuel can, cones, extinguisher and two on-foot lighting controls. Equipment is decorative.
- Industrial crusher with its own local three-mode warning lights.
- Native Dirt Town mod format 2.
- No external mod loader or runtime dependencies.

## Supported Vehicles

- Nordic Wheel Loader
- Nordic Crawler Excavator
- Nordic Articulated Hauler
- Nordic Crawler Dozer
- Nordic Service Pickup
- Nordic Industrial Crusher

## Installation

1. Subscribe to the mod on Steam Workshop.
2. Launch Dirt Town.
3. Enable the mod in the Mods menu.
4. Order a Nordic vehicle at the station.
5. Enter the driver's seat and start the engine. The crusher has separate local controls.

## Controls (drivable vehicles)

| Key | Function |
|---|---|
| B | Warning lights ON / OFF |
| V | Next flash pattern |
| G | Cycle bow and position lighting modes |
| H | Cycle quick profiles |
| P | Open or close lighting settings |

On the service pickup, use the red button on the bed side to toggle warning lighting and the yellow button to change the pattern.

## Flash Patterns

| Mode | Pattern |
|---|---|
| 1 | Alternating double |
| 2 | Synchronous double |
| 3 | Alternating triple |
| 4 | Single alternate |
| 5 | Outer / Inner |
| 6 | Centre out |
| 7 | Chase |
| 8 | Steady amber |
| 9 | Traffic left |
| 10 | Traffic right |
| 11 | Traffic split |
| 12 | Synchronous triple |
| 13 | Slow double |
| 14 | Rapid burst |
| 15 | Auto / Random |
| 16 | Alternating quad |
| 17 | Corner warning |
| 18 | Centre / full burst |

Auto / Random automatically selects a new warning pattern after 2–4 complete cycles. Steady and directional patterns are excluded from the random rotation.

## Position and Bow Lighting

Press **G** to cycle between:

- OFF
- Steady amber position lighting
- Warning flash
- Directional position lighting
- Combined steady amber position and warning flash

Directional position lighting uses white at the front, red at the rear and amber on the sides, where supported.

## Quick Profiles

Press **H** to cycle between:

1. Worksite
2. Transport
3. Traffic left
4. Traffic right
5. Traffic split
6. Position only
7. Warning OFF
8. Auto worksite
9. Night work
10. Amber position only
11. All-round work
12. Night perimeter
13. Scandinavian work
14. Parking warning
15. Inspection steady

## Lighting Settings

Press **P** to enter settings mode.

| Key | Function |
|---|---|
| V | Next setting |
| B | Decrease / Disable |
| G | Increase / Enable |
| H | Reset selected setting |
| P | Exit settings |

Available settings include:

- Flash pulse duration
- Pause duration
- Flash pattern selection
- Roof lightbar
- Front and side strobe modules
- Rear strobe modules
- Roof bow
- Lower bows and position markers
- Work-light lens glow
- Independent module and bow patterns
- Day/night optics, automatic reverse warning, rear advisor, work optics and startup sweep
- Save/load a custom profile and restart flash phases
- Reset all settings

Settings are stored individually for each vehicle.

## Open Source – For Mod Developers

The Nordic Lightbar project is open source and designed to encourage collaboration within the Dirt Town modding community.

Other developers are welcome to use, modify, improve and integrate the original Nordic lighting system into their own vehicle mods.

The [V14 developer source archive](Nordic_Lightbar_Source_V14.zip) includes:

- Original Luau lighting controllers and render adapters.
- New TOML control, state, panel and lamp rows for all six variants.
- Editable JSON geometry for 834 custom Nordic model nodes, with native transforms and triangle data.
- Integration instructions and MIT license.

This is a developer reference, not a standalone installer or a fully automated build pipeline. Integrate with your own authorized vehicle assets and SDK. Original game models, sounds and SDK code are excluded. Earlier source versions remain available in the [archive folder](archive/). Players do not need Python or an external mod loader.

## License

The original Nordic Lightbar source code and custom lighting assets are released under the **MIT License**.

You are free to use, modify and distribute these components, provided that the original copyright and license notice are retained.

Original Dirt Town assets, SDK files, sounds and third-party vehicle models are not covered by this license.

## Known Limitations

- The mod adds separate Nordic vehicle variants rather than automatically modifying every vehicle.
- Dynamic flashing light projection onto terrain is not currently supported.
- Native work and reverse lights follow the game's standard lighting behaviour.
- The mod contains flashing lights.
- Equipment props are decorative; the crusher has separate local controls.
- Changes to native value definitions may reset saved joint positions; back up older saves.

## Development & Credits

Developed by **Husky**, with AI-assisted programming, documentation and visual design.

Inspired by Scandinavian construction machinery and real-world vehicle warning lighting systems.

Community contributions, suggestions, bug reports and improvements are always welcome.

---

**Built for the Dirt Town community.**

Enjoy the mod!
