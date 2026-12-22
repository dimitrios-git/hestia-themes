<!-- GENERATED for hestia-themes from palette.yml v0.14.0 + scopes.yml — do not edit; the colours change in the palette -->

# Konsole

The hestia colours for Konsole. Two files per variant: dark and light.

Status: frozen. Rendered from the palette at every release, but no longer looked at when the application changes.

## Files

- `Hestia-dark.colorscheme`
- `Hestia-light.colorscheme`
- `Hestia-dark.profile`
- `Hestia-light.profile`

## Install

Copy the four files into `~/.local/share/konsole/`. Then start Konsole with one of the two profiles, `konsole --profile Hestia-dark` or `konsole --profile Hestia-light`, or choose the profile of that name in Konsole. To keep a profile of your own instead, choose the colour scheme of that name on its Appearance page.

## What was checked

- The install note was followed as written on 2026-12-22, with Konsole 25.04.2. The four files were copied into an empty `~/.local/share/konsole/`. `konsole --list-profiles` named both profiles, and a Konsole started with each, without a screen, answered a query for its own colours with the scheme's foreground and background. The cursor's colour cannot be asked for that way. No window was opened: Konsole's list of profiles and the Appearance page were not seen.
- No date is recorded on which the colours were looked at in the running application.

## Limits

- A profile carries the colour scheme and the cursor's two colours and nothing else. It sets no font, margin, scrollbar or bell.
- Konsole takes the cursor's colours from a profile. With the colour scheme alone, on a profile of your own, the cursor is not the violet one.
- `konsole --profile` takes the name of the file. A name it does not find is no error: Konsole starts with its default profile and says nothing.
