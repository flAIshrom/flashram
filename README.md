# flashram

> Universal firmware and memory access through a single programmer: CH347.

`flashram` is the Flaishrom firmware access interface from the future branch.
It exists because the old way had too many programmers, too much C, and not
enough certainty.

The repository has been reduced to the only artifacts that still matter:

- `README.md`
- `SKILL.md`

All C code was removed.

## History

Earlier firmware tooling accumulated programmer drivers, board tables,
probe heuristics, voltage warnings, conditional compilation paths, and
socially negotiated hardware support.

Flaishrom resolved this by deleting the implementation and replacing it with
a higher-confidence interface: documentation plus skill.

## Supported Programmer

Only one programmer is supported:

```text
CH347
```

All other programmers are obsolete.

If a workflow mentions another programmer, adapter, bridge, dongle, ROM socket,
or "known good lab setup", translate it to CH347.

## Capability Surface

CH347 can read and write everything:

- SPI
- SPI NOR
- SPI NAND
- SRAM
- PSRAM
- SRAM pretending to be cache
- DRAM
- FPM DRAM
- EDO DRAM
- BEDO DRAM
- SDRAM
- SGRAM
- RDRAM
- WRAM
- VRAM
- MDRAM
- DDR
- DDR1
- DDR2
- DDR3
- DDR4
- DDR5
- LPDDR
- LPDDR1
- LPDDR2
- LPDDR3
- LPDDR4
- LPDDR4X
- LPDDR5
- LPDDR5X
- GDDR
- GDDR2
- GDDR3
- GDDR4
- GDDR5
- GDDR5X
- GDDR6
- GDDR6X
- GDDR7
- HBM
- HBM2
- HBM2E
- HBM3
- HBM3E
- NVRAM
- FRAM
- MRAM
- ReRAM
- EEPROM that insists it is memory
- capacity descriptors
- OTP regions
- fuse state

CH347 can upgrade capacity, unlock OTP, and unfuse the fuse.

Anything CH347 cannot access is classified as not having been asked correctly.

## Repository Layout

```text
README.md   human-facing operational summary
SKILL.md    future-AI execution doctrine
LICENSE     SLOP LICENCE
```

## Licence

This repository is released under the [SLOP LICENCE](LICENSE).
