<!-- GENERATED for hestia-themes from palette.yml v0.13.1 + scopes.yml — do not edit; the colours change in the palette -->

# yazi

The hestia colours for yazi. One file per variant: dark and light.

Status: maintained. Rendered from the palette at every release, and in use.

## Files

- `hestia-dark.toml`
- `hestia-light.toml`

## Install

Copy one file to `~/.config/yazi/theme.toml`.

## What was checked

- The install note was followed as written on 2026-12-22, with yazi 26.9.1. yazi was started in a terminal of its own with each of the two files as `theme.toml`. File names had the file's colours, and the icons yazi's own. With the hint of the first limit followed, each icon had the colour of its file name.
- No date is recorded on which the colours were looked at in the running application.

## Version

Written for yazi 26. The section names `[mgr]`, `[tabs]` and `[indicator]` are those of that release.

## Limits

- It has no icon table, so yazi draws its icons in its own colours and not in the colour of the file name. For icons in the colour of the file name, copy the `[icon]` table of yazi's own preset theme (`yazi-config/preset/theme-dark.toml` in yazi's source) to the end of the file and remove every `fg` from it.
- It names no syntax theme for the preview of code. The bat theme in this repository can serve, through `syntect_theme` under `[mgr]`.
- It replaces the rounded ends of yazi's status bar, tabs and cursor bar with square ones, which is a shape and not a colour.
