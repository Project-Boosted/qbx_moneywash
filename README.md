# qbx_moneywash

A two-stage money wash resource for **Qbox** using **qbx_core**, **ox_lib**, and **ox_inventory**.

This version includes:
- **1 exterior entry teleport**
- **1 interior exit teleport**
- **2 wash points for Stage 1**
- **2 wash points for Stage 2**
- support for your custom items:
  - `black_money`
  - `wet_money_roll`
  - `money`

---

## Features

- Two-step money washing flow
- Hidden interior access via teleport/elevator system
- Two usable locations for each wash stage to reduce crowding
- Config-based coordinates and timings
- Basic distance validation to help prevent abuse
- Clean payout percentage configurable in `config.lua`
- Uses current Qbox-style player handling

---

## Item Flow

### Stage 1
`black_money` -> `wet_money_roll`

### Stage 2
`wet_money_roll` -> `money`

Only wet money created through this script can be cleaned at Stage 2.

---

## Required Items

Make sure these items exist in your items file:

```lua
['wet_money_roll'] = {
    label = 'Wet Mmoney Roll',
},

['money'] = {
    label = 'Money',
},

['black_money'] = {
    label = 'Dirty Money',
},
