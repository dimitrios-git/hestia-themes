<!-- GENERATED for hestia-themes from palette.yml v0.14.0 + scopes.yml — do not edit; the colours change in the palette -->

# Vimium

The hestia colours for Vimium. Two files per variant: dark and light.

Status: maintained. Rendered from the palette at every release, and in use.

## Files

- `hestia-dark.css`
- `hestia-light.css`
- `hestia-dark-userContent.css`
- `hestia-light-userContent.css`

## Install

Paste the whole of `hestia-dark.css` into "CSS for Vimium UI" under Advanced Options on Vimium's options page. In Firefox the `-userContent.css` file does the same from the profile instead: copy it to `chrome/userContent.css` in the profile and set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.

## What was checked

- The install note has not been followed as written.
- No date is recorded on which the colours were looked at in the running application.

## Version

Written against Vimium 2.4.2. Every selector repeats one of Vimium's own, so a later Vimium may need other ones.

## Limits

- Vimium keeps the pasted text in its settings and does not read a file, so the paste is repeated in every browser profile.
- The `-userContent.css` file outranks the setting. With it in place, a change made in "CSS for Vimium UI" has no effect.
- A file is one variant. It does not follow the browser's dark or light preference.
