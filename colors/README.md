<!-- GENERATED for hestia-themes from palette.yml v0.14.0 + scopes.yml — do not edit; the colours change in the palette -->

# Vim and Neovim

The hestia colours for Vim and Neovim. The dark and the light variant are in the same file.

Status: maintained. Rendered from the palette at every release, and in use.

## Files

- `hestia.vim`

## Install

With a plugin manager, name this repository: for vim-plug the line is `Plug 'dimitrios-git/hestia-themes'`. Without one, copy `hestia.vim` into `~/.vim/colors/` (Neovim: `~/.config/nvim/colors/`). Then `:set background=dark` or `light`, and `:colorscheme hestia`.

## What was checked

- The install note was followed as written on 2026-12-22, with Vim 9.1 (patch 1244) and Neovim 0.10.4. Of the two ways the note gives, the second was followed: the file was copied, and each editor, started without a user configuration, loaded the colourscheme with `background` dark and light and printed no message. The line for a plugin manager was not run: the tree of this repository was put on each editor's runtime path by hand instead, which is where a manager puts it, with the same result. No window was opened.
- No date is recorded on which the colours were looked at in the running application.

## Version

Stated for Vim 8.2 or newer and for a maintained Neovim. It was tried with the versions the install note was followed with, and with no other.

## Limits

- With `termguicolors` set the colours are the palette's exact values; without it they are cells of the terminal's 256 colours, picked by hand.
- Vim in a terminal with fewer than 256 colours gets no colours from the file: only bold, underline and reverse, from the block named under Attribution.
- Vim and Neovim find the parts of a file differently (Neovim's treesitter parses where Vim matches patterns), so where one colour ends and the next begins can differ between the two, for example in Markdown and at TODO markers.

## Attribution

- The palette's ancestor is wildcharm, by Maxim Kim (https://github.com/vim/colorschemes): the hestia palette was derived from it.
- The fallback for terminals with fewer than 256 colours, the last block of `hestia.vim`, is wildcharm's own, less six lines.
- wildcharm is distributed under the Vim license.
- The text of the Vim license is in `LICENSES/vim.txt`, at the top of this repository.
