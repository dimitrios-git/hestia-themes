<!-- GENERATED for hestia-themes from palette.yml v0.14.0 + scopes.yml — do not edit; the colours change in the palette -->

# swaynag

The hestia colours for swaynag. One file per variant: dark and light.

Status: maintained. Rendered from the palette at every release, and in use.

## Files

- `hestia-dark.conf`
- `hestia-light.conf`

## Install

Copy one file to `~/.config/swaynag/config`, or start swaynag with `--config /path/to/hestia-dark.conf`.

## What was checked

- The install note was followed as written on 2026-12-22, with swaynag 1.10.1. In a sway session without a screen, swaynag was started with `--config` and each of the two files, and once with the light file copied to the place the note names. A picture of each bar had the file's colours. No button was pressed and the details pane was not opened.
- No date is recorded on which the colours were looked at in the running application.

## Limits

- It is a whole configuration file.
- Without `-t`, swaynag shows a message of its `error` type. Both files give `error` and `warning` the same red banner, so the dark and the light file look alike there, but for the details pane. A variant's ground colours show with a type of your own.
- Beside the colours it names a font (Lilex Nerd Font Mono 11) and sets the padding and the gaps of the buttons.
