# Ender 5 Upgrade: CoreXY, triple-Z and Klipper

A UBC Rapid design team project to turn a stock Creality Ender 5 into a reliable printer that is easy to maintain. The biggest piece is a triple-Z bed levelling system that we designed ourselves.

<!-- TODO before merging: add a photo of the printer here, e.g. ![The upgraded printer](Images/printer.jpg) -->

![Self-designed triple-Z parts](Images/triple-z-parts.png)

## Why we did it

When we started, the team had three working printers, and only one of them could print materials like ABS or TPU. Many of the others were old, could not level their own beds and had very little documentation, so a failed print often meant hours of searching forums.

We chose to upgrade the Ender 5 for resilience over speed. We wanted a printer that keeps working and is easy to fix when something goes wrong, using spare parts from the workshop where we could. The proposed budget was about $500 CAD.

## What we changed

| System | Stock | Upgrade |
|---|---|---|
| Motion | Cartesian | CoreXY, using the ZeroG Mercury One.1 conversion |
| Bed | Cantilevered, single leadscrew | Three independent leadscrews, self-designed |
| Extruder | Bowden | Direct drive Sherpa Mini on an EVA toolhead |
| Bed probe | None | Cartographer V4 |
| Mainboard | Creality board | BTT Octopus Pro v1.0 |
| Firmware | Marlin | Klipper on a Raspberry Pi |

## Triple-Z bed levelling

The bed rests on three points: one arm in each front corner and one at the middle of the back. Each point has its own leadscrew and motor, so the printer can tilt the bed until it is level.

Each arm holds two 150 mm linear rods, 8 mm in diameter with an 8 mm gap between them. The gap forms a channel, and a threaded steel ball under the bed slides along it as the arm moves. We picked this over spherical bearings because most of the parts could be 3D printed or were already in the workshop.

Nothing locks the bed to the arms. If one arm ends up far out of position the bed lifts off, which is meant to protect it from being bent or damaged.

### Front arm versions

![Front arm V2.1, V3 and V4.2](Images/front-arm-versions.png)

The first versions used a solid plate. V4.2 has cut-outs in the plate and rounded edges.

### Design rules we followed

- Holes printed upright are teardrop shaped with a 110° corner, so the top does not sag.
- Walls are at least 2 mm thick, based on a 0.4 mm nozzle.
- Parts were first modelled at exact size, with tolerances, fillets and material savings added later.
- Rods are held with two-piece C-clamps, so both halves print flat and tighten with screws.

## Key decisions

**Mercury One.1 over Endorphin.** Once we priced out the parts, Mercury cost only about $30 CAD more. It is a full CoreXY system, it is easier to upgrade, and it avoids the Endorphin's 5 m belt, which would be harder to source and replace.

**Independent leadscrews over a single shared motor.** Three screws on one motor stay in sync, but they cannot level the bed. Separate motors can.

**A new mainboard over CAN bus.** Triple-Z needs three motor drivers on its own, and the stock board did not have enough. The Octopus Pro has eight, which was simpler than linking several boards and leaves room for all-wheel drive.

## Status

<!-- TODO before merging: say what is built and printing, and add results (bed tilt before and after, print speed, final cost, a test print). -->

`Klipper/printer.cfg` is a starting configuration. Values marked `### VERIFY` still need to be measured or tuned on the printer, so please don't run it as is.

## What's in this repo

| Folder | Contents |
|---|---|
| [`Components`](Components) | SolidWorks parts. Current versions are in `SLDPRT files`, older ones in its `Archive` folder, and bought parts in `Base Components` |
| [`Klipper`](Klipper) | `printer.cfg` and a [setup guide](Klipper/klippersetupguide.md) from flashing to calibration |
| [`Documents`](Documents) | Proposal, work document, bill of materials, parts list and an ABS print profile |
| [`Research`](Research) | Notes and links from early research |

## Team

George Wang, Terence Liu and Melene Rapold, UBC Rapid.

<!-- TODO before merging: agree on one line each for who designed and built what. -->

## Credits

This project builds on [ZeroG Mercury One.1](https://docs.zerog.one/manual/build/mercury_eva), the [Sherpa Mini extruder](https://github.com/Annex-Engineering/Sherpa_Mini-Extruder), [Klipper](https://www.klipper3d.org/) and [Cartographer](https://cartographer3d.com/).
