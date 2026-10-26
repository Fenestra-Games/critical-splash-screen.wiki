# Crit thresholds

A crit is normally a natural 20. Some characters crit on 19 or lower, for example with Improved Critical.

The module decides the threshold in this order:

1. The **Crit on** value set for that character in [[Per-character setup]].
2. The character's own `weaponCriticalThreshold` flag from the sheet, when it is below 20.
3. A plain natural 20.

Advantage and disadvantage are handled: only the die that counts is checked.

## Fumbles

A fumble is always a natural 1 on the counted die.

> [!IMPORTANT]
> **AMEND:** 📷 Screenshot needed: a character sheet showing a lowered crit threshold, next to the setup row.
