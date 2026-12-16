# Chip graphics instructions

## For the agent
Select `pkg:clod/com.clodhub/chip-graphics`; connect `theme` to the theme component. Set `denominations` from the recipe's chips answer (starting chips and blinds decide which denominations are useful; always include 1) and leave `chipColours` at `casino` unless the user wants other colours.

- Select package `pkg:clod/com.clodhub/chip-graphics` version `0.13.0`.
- Settings to configure:
  - `denominations` (string, label; optional; default `casino 5000 1000 500 100 25 5 1`)
  - `chipColours` (string, label; optional; default `casino`)
- Connect the provided `chip-graphics` (com.clodhub/chip-graphics 2.0.0) to the consumer that needs it.
- Supply `theme` (com.clodhub/theme 2.0.0) from the component that provides it.
- No accounts or keys are needed.

## For the developer
Choose denominations so a typical stack is a handful of chips (a stack over twelve becomes two). Pass spots from `table-layout` as fractions of the table to the flight functions. Keep `chip-model` the single source of truth; regenerate the Swift and Kotlin fixtures with `node tests/make-fixtures.ts` after any change.

## How to check
From the component directory:

- `node --test tests/web.test.ts` (web, required-local; tools: node 26.14)
- `python3 tests/native.py apple` (apple, platform; tools: python3 3.12, swiftc 6.4, xcrun 72)
- `python3 tests/native.py android` (android, platform; tools: java 26.0, kotlinc 2.4, python3 3.12)
- `python3 -m clod review <digest> --store STORE --policy POLICY --trusted --allow-network` runs the packaged checks.
