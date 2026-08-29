# Proposal: gigabit-ethernet-interface

> Marker: AUTO (autonomous mode; auto-approved, reviewable after the fact)

## Why

Add the requested gigabit Ethernet PHY interface to the top schematic while preserving parseability and documenting any remaining ERC work.

## What Changes

- Place `Interface_Ethernet:KSZ9031RNXCA` as the Ethernet PHY and wire its power, crystal, reset, MDIO/MDC, interrupt, and RGMII signals.
- Add `Connector_Generic:Conn_02x07_Odd_Even` as the magjack placeholder and set its Value to the requested MagJack part.
- Add `Connector_Generic:Conn_02x10_Odd_Even` as the RGMII bridge header and route the PHY RGMII signals to it.
- Add `Device:Crystal` at 25 MHz plus the required load capacitors.
- Add 3V3 feed via `Device:FerriteBead` and decoupling capacitors, one 100 nF per PHY supply pin, plus a 10 k reset pull-up and 100 nF reset capacitor.
- Connect MDIO, MDC, reset, and interrupt to free LPC4320 GPIO pins, choosing pins only after checking the MCU symbol/pinout and any strapping constraints.
- Update docs with the new interface, parts, and any residual work or constraints discovered during integration.
