# Peripheral Register Maps

Draw.io register map diagrams documenting bit layouts, reset values, R/W access, and reserved bits for hardware and verification reference.

## Current Maps
- `SPI_Register_Map.drawio` — Control (`SPICR1`, `SPICR2`), baud (`SPIBR`), status (`SPISR`), and data (`SPIDR`) registers.

## Conventions
- **R / W:** Read / Write access per bit field.
- **Reset:** Default bit values out of reset.
- **Reserved:** Unused/reserved bits (`0` or shaded) that should be handled carefully during writes and checks.
