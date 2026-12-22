<!-- GENERATED for hestia-themes from palette.yml v0.13.1 + scopes.yml — do not edit; the colours change in the palette -->

# swaylock

The hestia colours for swaylock. One file per variant: dark and light.

Status: maintained. Rendered from the palette at every release, and in use.

## Files

- `hestia-dark.conf`
- `hestia-light.conf`

## Install

Copy one file to `~/.config/swaylock/config`, or start swaylock with `--config /path/to/hestia-dark.conf`.

## What was checked

- The install note was followed as written on 2026-12-22, with swaylock 1.8.2. In a sway session without a screen, swaylock was started with `--config` and each of the two files, and once with the light file copied to the place the note names. A picture of each lock screen had the file's ground, ring and inside colours. It was ended by its unlock signal, so no password was typed and the colours of typing, checking and a wrong password were not seen.
- No date is recorded on which the colours were looked at in the running application.

## Limits

- It is a whole configuration file, because swaylock cannot include one file in another.
- Beside the colours it names a font (Lilex Nerd Font Mono), sets the size of the indicator and switches on the Caps Lock indicator and the count of failed attempts.
