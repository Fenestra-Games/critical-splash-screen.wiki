# FAQ and troubleshooting

## Nothing happens on a crit

- Make sure a GM is logged in. All effects run on the GM's client.
- Check that Sequencer and Critical Splash Screens are both enabled.
- Open the browser console (F12). On load you should see "Critical Splash Screens | Ready, listening for natural 20s and 1s."

## The image doesn't show

Check the image paths in [[Global settings]] and [[Per-character setup]]. If they point at a file that no longer exists, nothing is drawn.

## I get a sound but no image

The character and the default image are both unset or missing. Set a default in [[Global settings]].

## A character with a lowered crit range doesn't trigger

See [[Crit thresholds]]. Set **Crit on** by hand for that character.

## Several sounds play at once

Only the GM client should trigger sounds. Make sure only one GM is connected, and that no other module is also playing sounds on crits.

## "No manifest URL provided"

The module was copied in by hand. Remove it and install again using the manifest URL in [[Installation]].

## Reporting a bug

Open an issue at https://github.com/Thriceisalways/critical-splash-screen/issues, or email support@fenestra.gripe. Include the Foundry version, the module version, steps to reproduce, and any red console errors.

> [!IMPORTANT]
> **AMEND:** Add any real questions players ask you here.
