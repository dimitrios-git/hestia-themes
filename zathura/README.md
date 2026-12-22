<!-- GENERATED for hestia-themes from palette.yml v0.13.1 + scopes.yml — do not edit; the colours change in the palette -->

# zathura

The hestia colours for zathura. One file per variant: dark and light.

Status: maintained. Rendered from the palette at every release, and in use.

## Files

- `hestia-dark.conf`
- `hestia-light.conf`

## Install

Copy one file beside your `zathurarc` and add the line `include hestia-dark.conf` to it.

## What was checked

- The install note was followed as written on 2026-12-22, with zathura 0.5.11. In a sway session without a screen, zathura opened a blank page with a `zathurarc` of that one line and the file beside it, once for each of the two files. A picture had the file's ground and status bar; the page was recoloured with the dark file and white with the light one. The input bar, the completion and the index were not opened.
- No date is recorded on which the colours were looked at in the running application.

## Limits

- The dark file switches the recolouring of pages on (`set recolor true`), so a document is shown in the theme's colours until you toggle it. The light file switches it off.
