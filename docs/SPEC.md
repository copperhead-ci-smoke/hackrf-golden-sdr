# Specification

copperhead keeps this in step with the design.

## Ethernet interface

- Add a gigabit Ethernet PHY using `Interface_Ethernet:KSZ9031RNXCA` on the top sheet.
- Add a `Connector_Generic:Conn_02x07_Odd_Even` placeholder for the RJ45 magjack, with the connector value set to the selected MagJack part name.
- Add a `Connector_Generic:Conn_02x10_Odd_Even` bridge header for the RGMII interface.
- Use a 25 MHz crystal with load capacitors on the PHY XI/XO pins.
- Feed PHY 3V3 through a ferrite bead and local 100 nF decoupling, one capacitor per supply pin where applicable.
- Add a 10 k reset pull-up with 100 nF reset capacitor.
- Route RGMII TX/RX data, TX_CLK, and RX_CLK to the bridge header.
- MDIO, MDC, reset, and interrupt wiring to LPC4320 GPIOs is intentionally deferred in this run because the installed KiCad libraries do not expose a verifiable LPC4320 symbol/pinout here.

## Remaining work

- Assign the PHY control pins to verified LPC4320 GPIOs in a follow-up when the MCU symbol/pinout is available for machine-checked selection.
- Run ERC/DRC cleanup after the new Ethernet sheet content is finalized.
