# Pneumatic Mini Car

**A compressed-air engine designed to drive a four-wheel mini car.** Created by Dylan Oliver in Siemens NX.

[![Assembled pneumatic mini car](assets/drawings/sheet-04.jpg)](assets/drawings/sheet-04.jpg)

[View the exploded assembly](assets/drawings/sheet-05.jpg) · [Open the assembly drawing](assets/drawings/sheet-06.jpg) · [Browse every drawing](#drawings)

## Project overview

The pneumatic mini car uses two reciprocating pistons and timed valves to turn a shared crankshaft. The crankshaft drives the front wheels, while a separate rear axle supports the vehicle and lets its wheels spin freely.

| | |
| --- | --- |
| **Vehicle** | Four-wheel mini car |
| **Power** | Compressed air |
| **Engine** | Two cylinders with reciprocating pistons |
| **Drive** | Front-wheel drive through a shared crankshaft |
| **Approximate size** | 7.5 in high × 11.5 in wide × 12 in long |
| **CAD software** | Siemens NX |

## Design

### Pneumatic engine

A compressed-air tank sits in a compartment at the rear. Two intake lines route air to the cylinders. Each cylinder has a timed valve that opens the intake for the power stroke and then allows spent air to leave through the exhaust. The pistons work in opposition: as one approaches the top of its stroke, the other approaches the bottom. This alternation keeps the crankshaft turning through the cycle.

### Drivetrain

Connecting rods transfer piston motion to the shared crankshaft. Threaded ends connect the crankshaft directly to the front wheels, which provide the drive and help carry the engine through its rotation. At the rear, a separate axle supports the vehicle while allowing the wheels to rotate freely.

### Air routing and structure

Intake pipes run along the sides of the steam chest. Exhaust pipes route upward and also provide support points for the upper cover. The assembled and exploded views leave out the top cover and air-tank insertion area to show the internal components.

## CAD and drawings

The 3D design and engineering drawings were created in **Siemens NX**. Siemens currently presents its CAD software under the [Designcenter CAD](https://www.siemens.com/en-us/technology/nx-cad/) name; this is Siemens' official product page.

The complete 36-page document has been exported as images in [`assets/drawings/`](assets/drawings/). Select a sheet below to open the full-size page. The drawing sheets contain dimensions, thread callouts, tolerances, fit designations, and material or finish notes where specified.

| Page | Sheet | Description |
| ---: | --- | --- |
| 1 | [Project cover](assets/drawings/sheet-01.jpg) | Project title page with a shaded assembled vehicle view. |
| 2 | [Design details](assets/drawings/sheet-02.jpg) | Vehicle dimensions, crankshaft drive, valve operation, and piston timing. |
| 3 | [Air routing and assembly notes](assets/drawings/sheet-03.jpg) | Air tank compartment, intake and exhaust routing, and assembly view notes. |
| 4 | [Assembled vehicle render](assets/drawings/sheet-04.jpg) | Shaded assembled view of the four-wheel vehicle. |
| 5 | [Exploded vehicle render](assets/drawings/sheet-05.jpg) | Shaded exploded view showing how the major components fit together. |
| 6 | [Assembly drawing](assets/drawings/sheet-06.jpg) | Assembled engineering view with numbered component callouts and parts list. |
| 7 | [Exploded assembly drawing](assets/drawings/sheet-07.jpg) | Exploded engineering view with numbered callouts and parts list. |
| 8 | [Connecting rod](assets/drawings/sheet-08.jpg) | Rod geometry and end features that transfer piston motion to the crank. |
| 9 | [Crank box](assets/drawings/sheet-09.jpg) | Crank box body dimensions, section, and mounting features. |
| 10 | [Crank box top view](assets/drawings/sheet-10.jpg) | Top view locating crank box mounting and cover features. |
| 11 | [Crank pin](assets/drawings/sheet-11.jpg) | Pin dimensions and threaded ends for the crank mechanism. |
| 12 | [Crankshaft](assets/drawings/sheet-12.jpg) | Main crankshaft dimensions, journals, and symmetric layout. |
| 13 | [Crankshaft front and back](assets/drawings/sheet-13.jpg) | End views showing crank and shaft geometry. |
| 14 | [Cylinder](assets/drawings/sheet-14.jpg) | Cylinder body, bore, ports, and mounting hole pattern. |
| 15 | [Cylinder top](assets/drawings/sheet-15.jpg) | Cylinder top component with port and fastener locations. |
| 16 | [Intake](assets/drawings/sheet-16.jpg) | Intake component dimensions, material, and threaded ends. |
| 17 | [Piston](assets/drawings/sheet-17.jpg) | Piston profile, dimensions, and connecting feature. |
| 18 | [Valve cam](assets/drawings/sheet-18.jpg) | Cam profile and features used to time valve motion. |
| 19 | [Valve connecting rod](assets/drawings/sheet-19.jpg) | Link connecting the valve mechanism to its moving parts. |
| 20 | [Valve rod](assets/drawings/sheet-20.jpg) | Valve rod profile and connection locations. |
| 21 | [Steam chest](assets/drawings/sheet-21.jpg) | Steam chest body with port, mounting, and section details. |
| 22 | [Steam chest cover](assets/drawings/sheet-22.jpg) | Cover plate geometry with port and fastener pattern. |
| 23 | [Cam plate](assets/drawings/sheet-23.jpg) | Plate that supports or locates the valve cam assembly. |
| 24 | [Steam cover](assets/drawings/sheet-24.jpg) | Upper cover component with section and mounting details. |
| 25 | [Wheel](assets/drawings/sheet-25.jpg) | Wheel profile, hub, spokes, and polyurethane outer material callout. |
| 26 | [Front-to-back connecting rod](assets/drawings/sheet-26.jpg) | Long connecting member with end threads and fit callouts. |
| 27 | [Wheel rod back connection](assets/drawings/sheet-27.jpg) | Rear axle connection profile and threaded interfaces. |
| 28 | [Back wheel rod](assets/drawings/sheet-28.jpg) | Rear wheel rod dimensions and wheel-to-axle interfaces. |
| 29 | [Exhaust pipe](assets/drawings/sheet-29.jpg) | Exhaust pipe routing profile and connection details. |
| 30 | [Intake pipe](assets/drawings/sheet-30.jpg) | Bent intake pipe profile, section, and connection features. |
| 31 | [Intake pipe connector](assets/drawings/sheet-31.jpg) | Connector geometry between the intake plumbing and engine. |
| 32 | [Intake pipe connector section](assets/drawings/sheet-32.jpg) | Section view detailing the connector passage and wall profile. |
| 33 | [Crank box cap](assets/drawings/sheet-33.jpg) | Cap dimensions, port and fastener layout, and mounting interface. |
| 34 | [Crank box cap, second view](assets/drawings/sheet-34.jpg) | Additional views and section detail for the crank box cap. |
| 35 | [Back wheel](assets/drawings/sheet-35.jpg) | Rear wheel profile, hub, spokes, and material callouts. |
| 36 | [Rod pin](assets/drawings/sheet-36.jpg) | Small threaded rod pin dimensions. |

## Materials

- **Aluminum 6061** is specified for most machined components.
- **Brass** is specified for the intake component.
- **Polyurethane** is specified for the wheel outer material.

Refer to each drawing for its specific material, finish, fit, and tolerance notes.

## Good to know

- The technical document notes that manufacturing was planned to begin in January. This repository does not include build records, test results, or confirmation that the vehicle was completed.
- The repository contains exported drawing images, not the original NX part or assembly files. The images are useful for review but do not replace source CAD or manufacturing-ready drawing files.
- No setup or installation steps apply; this repository documents a mechanical design.

## Repository contents

```text
Dylan-Project/
├── README.md
└── assets/
    └── drawings/    36 exported technical document pages
```

## License

No license has been specified.
