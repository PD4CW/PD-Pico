**English** · [Nederlands](README.nl.md) · [Deutsch](README.de.md)

# PD-Pico v1: a solar WSPR pico balloon tracker with GPS

A tiny home-designed tracker that sends **WSPR on 20 m** with **GPS** position, powered only by six small solar cells. With cells, antennas and hanger the whole payload weighs **4.78 g** (4.49 g with the thinnest antenna wire). It is built to float around the world at about 14 km altitude for months, and to be heard by thousands of WSPR receivers worldwide.

<img src="docs/hero.jpg" alt="PD-Pico v1, triangle of solar cells at 20 degrees" width="720">

## What it does
- **WSPR on 20 m**, heard worldwide through the ionosphere: a normal report (callsign, locator, power) plus U4B-style and Traquito extended telemetry (position to about 3 km, altitude, temperature, voltage, speed).
- **GPS** for position, altitude and exact time. GPS and transmitting never happen at the same time, so the peak load stays low.
- **No battery**: it runs straight from the solar cells and starts at sunrise.
- **More sun, more power**: normally about 10 mW radiated. When the cells deliver more, the transmitter rail is raised, and in bright sun it can switch to a bridge mode with up to about 60 mW.
- **Frequency drift is measured, not guessed**: the crystal sits against a temperature sensor, the tracker learns its crystal curve from GPS fixes and corrects the frequency every second.

## The design in short
| | |
|---|---|
| Main board | 4 layers, 0.8 mm, a hexagon about 28 mm across; all parts on one side, fully assembled by the board house |
| Brain | a low-power 32-bit microcontroller on its own 1.8 V regulator; its crystal and internal PLL generate the 20 m signal directly, no separate synthesizer chip |
| Tuning | two varicaps on the crystal, a small series coil and an on-board charge pump that almost doubles the tuning voltage, so even a cold crystal still lands in its own WSPR slot |
| Transmitter | a small dual buffer on an adjustable rail from a boost converter; feeds a centre-fed half-wave dipole (2 × 5.16 m) |
| Mast ("pen") | sawn from the same panel and slotted upright through the middle of the board; carries the GPS T-dipole (2 × 46 mm), the upper 20 m leg and the hanging eye |
| Solar cells | 6 cells of 20 × 19.5 mm, 2 in series per string, 3 strings in parallel |
| Two shapes, one board | **triangle**: three faces of two cells, tilted 20°, around the board (the main version); **flat**: three arms of two cells on thin, stiff carrier wires |
| Programming | a break-off strip with a pin header and level shifters, plus six test pads that stay reachable after the build |

## From panel to payload
The board house delivers one panel: the hexagon, the mast alongside it and the programming strip. After programming, the strip is broken off and filed flush, the mast is sawn off and slotted upright through the board, and the cells are soldered on.

| | |
|---|---|
| <img src="docs/panel-top.jpg" alt="Panel as delivered, component side" height="330"> | <img src="docs/panel-bottom.jpg" alt="Panel as delivered, cell side" height="330"> |
| The panel as it comes from the board house: hexagon, mast and programming strip | Cell side of the panel, with the labelled programming header |

## Why a tilted triangle?
WSPR is planned for the **worst rotation** of the payload relative to the sun. A flat panel gives almost nothing at low sun. A triangle of three faces, tilted 20°, always has one or two faces towards the sun. With a solar model over a whole year of flying around the world, the triangle has **about 6-12 silent days per year**; the flat variant has about 39-48. The flat version is kept as an option, and the same board carries both.

<img src="docs/plat.jpg" alt="Flat variant with three arms" width="720">

## Engineering behind it
- **Energy**: solar model per season and latitude, with the cells' real I-V behaviour, the dark face leaking a little current back, and the GPS fix as a gate (no time, no WSPR). Typical load for the whole board: rest 2.3-2.5 mW, GPS fix about 27 mW, transmitting 24-26 mW.
- **Cold**: at 13-15 km the air is about −50 to −68 °C. We combined almost 400,000 radiosonde soundings with over 300,000 temperature readings from flying WSPR balloons, split by sun angle and with and without battery. Small solar boards run about 20-40 °C warmer than the air, and the coldest moment is the first morning sun, exactly when the board wakes up.
- **Frequency**: the crystal is calibrated against the GPS PPS with a timer capture (better than 0.01 ppm in 10-30 s), its drift is learned per board, and the varicap pair pulls it within a wide window. With the charge pump about 99 % of boards can still reach their own WSPR slot down to −50 °C crystal temperature; if not, that slot is simply skipped.
- **Simulated before ordering**: a circuit simulation showed that the series coil, together with the crystal's own capacitance, could start a parasitic oscillation near 60 MHz instead of the crystal. A small damping resistor across the coil removes it with a wide margin, without losing tuning range. The charge pump was simulated over temperature too.
- **RF layout**: an unbroken ground plane on inner layer 1 under everything. The GPS feed is a 50 Ω coplanar line over that ground plane with a via fence, on the board and on the mast, and the 20 m feed runs symmetrically from the buffer. The area around the crystal is kept free of other traces and guarded with ground, nothing is placed under the GPS module, and clock harmonics are kept away from the GPS L1 band.
- **Brown-out safe**: nothing can be damaged by slowly rising or falling sun; firmware rules handle every low-voltage case.
- **Carrier wires** (flat variant): three stiff phosphor-bronze wires per arm carry the cells and do the wiring. Every cell is soldered at one edge only, so the cold cannot build up stress, and Kapton insulates the wires from the conductive cell backs.
- **Checks**: every board change is verified in KiCad itself (design-rule check with all severities, schematic against layout, no via in a pad, no ground islands), and the RF lines are compared trace by trace with the previous version after each change.

## Gallery
| | |
|---|---|
| <img src="docs/system-antennas.jpg" alt="Whole system with antennas" height="460"> | <img src="docs/plat-carrier-wires.jpg" alt="Flat variant, cells transparent" height="300"> |
| Whole system: hanging eye, upper 20 m leg along the line, GPS T-dipole, lower 20 m leg (long wires shortened in the picture) | Flat variant with transparent cells: three carrier wires per arm, Kapton sleeves and the four solder joints at the gap |
| <img src="docs/board-top.jpg" alt="Board, component side" height="330"> | <img src="docs/board-bottom.jpg" alt="Board, cell side" height="330"> |
| Component side (flies facing down, in the shade) | Cell side with the pads for both shapes and the test pads |
| <img src="docs/joint-triangle.jpg" alt="Triangle, cells at the board edge" height="300"> | <img src="docs/joint-flat.jpg" alt="Flat variant, joints at the gap" height="300"> |
| Triangle: upper and lower cell meet at the board edge; busbar end soldered to the pad in front of the cell | Flat: the four solder joints of one arm sit together at the gap between the two cells |

## Status (December 2026)
The area around the microcontroller and crystal was redesigned to add the tuning charge pump. The board passes all design-rule checks, the schematic matches the layout, and the RF lines are unchanged from the reviewed version. The new parts of the circuit were simulated. A last round of extra checks follows before anything is ordered. Nothing has been built or flown yet. Once it flies, it will show up in the WSPR spot database under **PD4CW**.

---
*Personal project by PD4CW. The pictures are renders of the design.*

© 2026 PD4CW. All rights reserved. The design, renders and texts may not be copied, reproduced or used without written permission.
