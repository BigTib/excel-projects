# Stock Check

An inventory tracker that flags items below their reorder level and totals what it would cost to restock

## What it does

- Tracks 18 items across 6 categories with stock, reorder level, and unit price
- Marks each item "OK" or "Re-Order." Currently 10 items need reordering
- Calculates how many units to order and the order cost per item
- Totals the restock: 38 units for about $257.62
- Has a lookup table where you type an item name and get its category, stock, quantity needed, and price

## Excel features used

- IF for the status column
- Reorder quantity = reorder level − stock
- Order cost = quantity × unit price
- Basic multiplication for total units and cost
- XLOOKUP for the lookup table
- IFERROR wrapper to make table look polished
- Currency formatting

## Data

Sample data I made up for practice.
