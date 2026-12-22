<!-- GENERATED for hestia-themes from palette.yml v0.14.0 + scopes.yml — do not edit; the colours change in the palette -->

# GNOME Terminal

The hestia colours for GNOME Terminal. One file per variant: dark and light.

Status: maintained. Rendered from the palette at every release, and in use.

## Files

- `hestia-dark.dconf`
- `hestia-light.dconf`

## Install

Find the id of the profile to colour (`gsettings get org.gnome.Terminal.ProfilesList default` prints the default one's), then load a file onto it: `dconf load /org/gnome/terminal/legacy/profiles:/:ID/ < hestia-dark.dconf`.

## What was checked

- The install note was followed as written on 2026-12-22, with dconf 0.40.0 and the settings schema of GNOME Terminal 3.56.2. The keys were loaded onto the default profile of an empty settings database and read back through GNOME Terminal's schema; the terminal itself was not opened.
- No date is recorded on which the colours were looked at in the running application.

## Limits

- The file holds the colour keys of one profile and nothing else. It sets no font, adds no profile, and leaves the menu bar and the window's own dark or light variant alone.
- Loading it overwrites the colours of the profile it is loaded onto.
