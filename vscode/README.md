<!-- GENERATED for hestia-themes from palette.yml v0.13.1 + scopes.yml — do not edit; the colours change in the palette -->

# Visual Studio Code

The hestia colours for Visual Studio Code. One file per variant: dark and light.

Status: maintained. Rendered from the palette at every release, and in use.

## Files

- `package.json`
- `themes/hestia-dark-color-theme.json`
- `themes/hestia-light-color-theme.json`
- `LICENSE`, a copy of the one at the top of this repository

## Install

The folder is an extension. In it, run `npx @vscode/vsce package -o ../hestia-theme.vsix` (this needs Node.js), then `code --install-extension ../hestia-theme.vsix`, and choose hestia dark or hestia light under Preferences: Color Theme.

## What was checked

- The install note was followed as written on 2026-12-22, with Visual Studio Code 1.151.1 and vsce 4.1.1. The package was built from the folder and installed into an empty extensions folder, where Visual Studio Code listed it; no window was opened.
- Looked at in the running application on 2026-10-31, with Visual Studio Code 1.136: the dark variant.

## Version

Needs Visual Studio Code 1.75 or newer.

## Limits

- It is on no marketplace; the extension is built from this folder.
- Visual Studio Code 1.127 did not register the folder when it was only linked into its extensions folder, which is why the note builds a package.
- `package.json` cannot carry a comment; its `version` is the version of the palette it was rendered from.
