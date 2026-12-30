# EDC17CP09 Swap Library

**Bosch EDC17CP09 (DDE7.3), BMW M57 3.0d, E70 X5 35d, running outside the donor car**

What a swap has to deal with: the DDE's wiring and the modules it expects to hear from.

It does not include software changes, coding, immobiliser / EWS work, flash files or dumps.

**Rough draft, untested.** Check everything before use on a vehicle.

| Page | What |
|---|---|
| [docs/MODULES.md](docs/MODULES.md) | Modules the DDE expects, their fault codes and the risks of removing them |
| [docs/WIRING_E70_DDE7_US.md](docs/WIRING_E70_DDE7_US.md) | DDE connector pinouts and power supply |
| [docs/WIRE_COLOURS_E70_DDE7_US.md](docs/WIRE_COLOURS_E70_DDE7_US.md) | DDE wire colours and power feed |
| [modules/](modules) | One file per module, with sources |
| [data/dfc_known.yaml](data/dfc_known.yaml) | Fault codes with a published meaning |

Related: [3G-Tacoma-M57-swap](https://github.com/th3cavalry/3G-Tacoma-M57-swap)

Please don't contribute dumps, flash files, XDFs, or anything containing a VIN or serial number.
