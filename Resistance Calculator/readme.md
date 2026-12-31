# Resistance Calculator

A circuit calculator that finds total resistance and current for resistors in series and in parallel

## What it does

- Takes up to 5 resistor values and a source voltage
- Converts units to ohms using a multiplier table (ohms, kilohms, milliohms)
- Calculates conductance (S) for each resistor
- Outputs series and parallel total resistance and current

## Example

Two 4 Ω resistors on a 12 V source:

| Result | Series | Parallel |
|--------|--------|----------|
| Total resistance | 8 Ω | 2 Ω |
| Total current | 1.5 A | 6 A |

## Excel features used

- Unit conversion with a lookup table: confirm function
- SUM for series resistance
- Reciprocal sum for parallel resistance
- IF to leave unused resistors blank
- Ohm's law (I = V / R)
- IFERROR wrapper to make table look polished

## Electrical concepts

Series resistance, parallel resistance, conductance, Ohm's law.
