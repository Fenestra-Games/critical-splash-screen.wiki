# Sounds and folders

## Which sound plays

For a crit or fumble the module picks, in order:

1. The character's own sound from [[Per-character setup]].
2. A random file from the crit or fumble sound folder in [[Global settings]].
3. Nothing, if neither is set.

The image and the sound play together. If there is a sound but no image, only the sound plays.

## Death sounds

When a token gets the "dead" status, a random file from the death sound folder plays for everyone. Keep this folder separate from your crit and fumble folders so they never mix.

## Folders

Use the folder button next to each field. Every file in the folder is eligible, so only put sounds in it.

## Why only the GM triggers it

Hooks fire on every connected client. If each player picked their own random sound, they would overlap. The GM's client picks once and Sequencer shares it with everyone.
