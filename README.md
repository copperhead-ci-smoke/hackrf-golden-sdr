# hackrf-golden-sdr

Golden-board test fixture for copperhead hosted agent runs.

The ECAD design under `ecad/` is the **HackRF One** by Great Scott Gadgets,
an open source software defined radio whose only data interface is USB 2.0
(LPC4320 MCU, MAX5864 baseband codec, MAX2837 transceiver, RFFC5072 mixer).
Imported unmodified from https://github.com/greatscottgadgets/hackrf
(`hardware/hackrf-one`, GPL-2.0 — see `ecad/LICENSE`).

It exists as a realistic, non-trivial reference design against which `do`
runs are exercised, e.g. "add a gigabit Ethernet interface".

This board was used for a copperhead chat smoke test.
