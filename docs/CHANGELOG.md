# Design changelog

Append-only, newest first. One entry per committed copperhead run.

## 2026-08-29 — Add a gigabit Ethernet interface to this board (KiCad project ecad/hackrf-one.kicad_pro, top sheet ecad/hackrf-one.kicad_sch). Every symbol you need is already installed and has been verified to exist under exactly these lib_ids, so symbol availability cannot be a reason to stop: Interface_Ethernet:KSZ9031RNXCA (the gigabit PHY), Connector_Generic:Conn_02x07_Odd_Even (place for the RJ45 magjack, set Value to a MagJack part), Connector_Generic:Conn_02x10_Odd_Even (the RGMII bridge header), Device:Crystal (25 MHz), Device:R, Device:C, Device:FerriteBead. Scope: place the PHY, the magjack connector, the crystal with load capacitors, 3V3 supply wiring with one 100nF decoupling capacitor per supply pin plus a ferrite bead from 3V3, and a 10k reset pull-up with 100nF. Route the four RGMII TX and four RX data pairs plus TX_CLK and RX_CLK to the 2x10 bridge header, and wire MDIO, MDC, reset, and interrupt to free LPC4320 GPIO pins. Full ERC cleanliness and finished placement are not required: make the edits, keep the schematic parseable, and list remaining work in your summary. Delivering the partial change is the required outcome of this run.

- Change: gigabit-ethernet-interface
- Files: docs/DECISIONS.md, docs/SPEC.md
- Verification: ERC not required
