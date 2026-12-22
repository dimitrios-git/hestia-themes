<!-- GENERATED for hestia-themes from palette.yml v0.13.1 + scopes.yml — do not edit; the colours change in the palette -->

# sway

The hestia colours for sway. One file per variant: dark and light.

Status: maintained. Rendered from the palette at every release, and in use.

## Files

- `hestia-dark.conf`
- `hestia-light.conf`

## Install

Add `include /path/to/hestia-dark.conf` near the top of your sway configuration and use the variables it defines in your own lines, such as `client.focused`.

## What was checked

- The install note was followed as written on 2026-12-22, with sway 1.10.1. `sway -C` validated a configuration that includes the file and uses its variables in four `client` lines; no session was started.
- No date is recorded on which the colours were looked at in the running application.

## Limits

- It defines eight variables (`$bg`, `$surface`, `$border`, `$text`, `$dim`, `$accent`, `$accent_fg`, `$focus`) and styles nothing by itself. A comment in the file shows four `client` lines that use them.
- It sets no desktop background, no cursor theme and no GTK setting.
