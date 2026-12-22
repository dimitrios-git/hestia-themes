<!-- GENERATED for hestia-themes from palette.yml v0.14.0 + scopes.yml — do not edit; the colours change in the palette -->

# mako

The hestia colours for mako. One file per variant: dark and light.

Status: maintained. Rendered from the palette at every release, and in use.

## Files

- `hestia-dark.conf`
- `hestia-light.conf`

## Install

Add `include=/path/to/hestia-dark.conf` as the LAST line of your mako configuration and run `makoctl reload`.

## What was checked

- The install note has not been followed as written.
- No date is recorded on which the colours were looked at in the running application.

## Limits

- The file ends in a section for urgent notifications, so a key written after the include would land in that section.
- That section also sets `default-timeout=0`, which is a behaviour and not a colour. An urgent notification stays until it is dismissed.
