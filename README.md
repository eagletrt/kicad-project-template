# <Board Name></board> - Board Documentation

E-Agle Trento Racing Team

> Anything already visible in the schematic or PCB is not repeated here: link to it instead.
> Delete this note and any N/A section before release. Replace every `<...>`.
> Keep this file short: details go in `docs/` and in the team documentation.

## 0. Header

| Field      | Value                                                      |
| ---------- | ---------------------------------------------------------- |
| Board name | <name></name>                                              |
| Code       | <board code></board>                                       |
| Revision   | <vN.M>                                                     |
| Date       | <YYYY-MM-DD></yyyy>                                        |
| Authors    | Designer: <full name></full>. Reviewer: <full name></full> |
| Status     | draft / produced / tested                                  |

### Changelog

| Rev  | Date                | Changes         | Why |
| ---- | ------------------- | --------------- | --- |
| v1.0 | <YYYY-MM-DD></yyyy> | Initial release |     |

The revision is also the git tag of the commit sent to production.

## 1. Overview

**Purpose:** <what the board does and where it sits in the vehicle. One or two sentences a new member understands. Say also what happens on the car if it is missing.></what>

**Position on the car:** <where it is mounted, for example "inside the battery container", "steering wheel">.

**Block diagram:** <image or link, for example `docs/block-diagram.png`>

**Interfaces to other boards:**

| Interface             | Connected to    | Notes |
| --------------------- | --------------- | ----- |
| <CAN, bitrate>        | <board></board> |       |
| <Supply, V and max A> |                 |       |

**Board data:**

| Parameter       | Value                      |
| --------------- | -------------------------- |
| Dimensions      | <mm x mm></mm>             |
| Layers          | <number></number>          |
| Copper weight   | <oz></oz>                  |
| Microcontroller | <part number, or none>     |
| ...             | <for example JLCPCB></for> |

**Connectors:**

| Ref       | Part                 | Function                |
| --------- | -------------------- | ----------------------- |
| <J1></j1> | <part number></part> | <power and CAN></power> |

## Rules for every board

### Documentation

Every project must be documented, in English, with these goals:

1. A novice reader must understand the main functions of the system (high level introduction, this README).
2. The interaction with external systems is explained at the right level of detail. Example: input *x* does not need a pull-up because *this* is the output configuration on board *a*.
3. Every decision is explained, so future members understand the reasons and do not repeat solved mistakes.

The documentation is written in Markdown and saved in this repository, in the `docs/` folder. It must contain:

- Calculations and formulas, for example filters, values chosen from the datasheet of the parts, and the explanation of the circuits. They are also written in the schematic, next to the components, and cite the datasheet or the source.
- Notes for the software team: how to do certain actions with the board (for example how to enable a function, which pin to set, in which order).
- Advice on how to mount and use the board.

### Datasheets

Every component of the project must have a link to its datasheet, pointing to a local copy.

- Parts of the team library: the library already contains the datasheet (field `Datasheet`).
- Parts that are not in the library (for example sensors used only by this board): save the PDF in `docs/datasheet/` and link it in the `Datasheet` field.
- Highlight the most important parameters. If a datasheet covers a series of parts, highlight the part used.

### Schematic fields

Parts of the team library already have these fields. Parts of the `Local` library and parts placed from the KiCad library must have them too, because they are needed for the BOM.

| Field                                               | Link | Use                                                         |
| --------------------------------------------------- | ---- | ----------------------------------------------------------- |
| Reference, Value, Footprint, Datasheet, Description | -    | standard KiCad fields                                       |
| `MPN`                                             | no   | complete manufacturer part number                           |
| `Supplier_URL`                                    | yes  | link to the product page of the supplier                    |
| `BOM_Name`                                        | no   | simple name of the part, see below                          |
| `IPN`                                             | no   | internal part number                                        |
| `Mating_PN`                                       | no   | connectors only: part number of the mating housing          |
| `Contact_PN`                                      | no   | connectors only: part number of the contacts (crimps)       |
| `Mating_Datasheet`                                | yes  | connectors only: datasheet of the mating part, if it exists |

The BOM presets `E-Agle Full` and `E-Agle Short` export these fields (BOM editor in the schematic, or `kicad-cli sch export bom`). The full definition of the fields is in the library documentation (`FIELDS.md`).

### BOM_Name

`BOM_Name` is a very simple and short name that everyone understands.

For simple, generic parts use a generic name: Resistor, Capacitor, Inductor, LED, RGB LED, Connector, Microcontroller, Diode, Zener diode, CAN transceiver, Relay, Voltage regulator, Crystal, Optocoupler, Mosfet, BJT, ...

If the part has a notable function, write something more specific, but not too much: Maintenance connector, TS connector, Precharge relay, HV Resistor, Isolated CAN transceiver, ...

### Naming of the project

Use `projectname-teamname`, all lowercase. Examples: `lv-bms-hw`, `steering-wheel-hw`.

## Documentation

- Design notes, calculations and decisions: `docs/`.
- Simulations: `docs/simulation/`.
- Datasheets of the parts that are not in the team library: `docs/datasheet/`.
- Team documentation (standards, how to design a board): .
- Design rules, stackup and net classes of the template: `design-rules/README.md`.
- Rules of the Formula Student regulations used by this board: <rule year, number, and where the text is saved in docs/>.

## Getting started

1. Install KiCad 10.0 and set the path variable `EAGLE_KICAD_LIBRARY` to the team library (see the team documentation).
2. Open `<project-name>.kicad_pro`.
3. Optional, once for each clone: enable the commit message check, see `hooks/README.md`.

## Folders

```
docs/            design documentation, simulations (docs/simulation), local datasheets (docs/datasheet)
design-rules/    JLC design rules for each variant (copy the one you need)
hooks/           git hooks (commit message check)
lib/             parts that are not in the team library (symbols, footprints, 3D models)
production/      files sent to production, one folder per revision
stm32cubemx/     CubeMX .ioc file (delete if the board has no STM32)
```

## License

See `LICENSE`.
