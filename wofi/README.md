<!-- GENERATED for hestia-themes from palette.yml v0.13.1 + scopes.yml — do not edit; the colours change in the palette -->

# wofi

The hestia colours for wofi. One file per variant: dark and light.

Status: maintained. Rendered from the palette at every release, and in use.

## Files

- `hestia-dark.css`
- `hestia-light.css`

## Install

Copy one file to `~/.config/wofi/style.css`, or start wofi with `--style /path/to/hestia-dark.css`.

## What was checked

- The install note was followed as written on 2026-12-22, with wofi 1.4.1. In a sway session without a screen, wofi was started in its dmenu mode with `--style` and each of the two files, and once with the light file copied to the place the note names. A picture of each launcher had the file's ground, frame, input field, border and selection colours. Nothing was typed and no entry was chosen. wofi printed one GTK message at each start, which the limits describe.
- No date is recorded on which the colours were looked at in the running application.

## Limits

- It is a whole stylesheet. Beside the colours it sets the paddings and the borders, square corners and a text size of 14px. It names no font.
- The colours are written into the file. It uses none of wofi's `--wofi-color` macros, so a colours file of yours changes nothing in it.
- The frame of the window is the colour that the sway file of this repository calls `$focus`, not the accent.
- With it, wofi 1.4.1 prints one GTK message when it starts (`gtk_widget_set_size_request: assertion 'height >= -1' failed`) and opens all the same. The margin and the padding of the input field bring it. It was not printed when wofi was started with `--height 400`.
- A stylesheet that wofi does not find is no error. wofi opens with GTK's own look and prints nothing.
