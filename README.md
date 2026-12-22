# hestia-themes

The colour themes of the hestia Linux desktop, dark and light, rendered from
one palette and published for people who want the themes without the project.

Each folder holds the theme of one application, with a README of its own: how
to install it, what was checked, and its limits. `themes.yml` lists everything:
what is themed, what is not, and what was decided against. `palette.yml` holds
the colours all of it is rendered from. The colorscheme for Vim and Neovim is
at `colors/hestia.vim`, where plugin managers look for it, and is described
below.

This repository was named `hestia.vim` until 2026-12-22. The old address
redirects here, so an existing install keeps updating.

## Vim and Neovim

A dark **and** light colorscheme for Vim and Neovim — violet accent, saturated
brand-anchored syntax hues, and a WCAG-AA contrast discipline behind every
colour choice. Vim and Neovim draw from one colour table — same palette, same
highlight groups in both.

![hestia dark — Python](img/hero-dark.png)

![hestia light — Python](img/hero-light.png)

### Features

- **One file, both variants** — `set background=dark` or `light` before (or
  after) `colorscheme hestia`; the scheme follows `&background`.
- **Vim and Neovim, one colour language** — Neovim's treesitter captures
  (`@keyword`, `@function.call`, …) and LSP semantic tokens are linked to the
  same highlight groups Vim's regex syntax uses, so what each colour *means*
  can't drift between the editors; diagnostics and their underlines are mapped
  to the palette too. (The two still tokenise differently — treesitter parses
  where Vim pattern-matches — so token boundaries can differ in places, e.g.
  markdown structure or `TODO` markers. The screenshots below are plain Vim.)
- **Truecolor with an exact 256-colour fallback** — with `termguicolors` you
  get the exact palette; without it, hand-picked xterm-256 cells.
- **Accessibility as a design rule** — every plain-text syntax foreground
  clears WCAG AA (4.5:1) against the ground and the cursor line of its
  variant.
- **A tasteful italic layer** — builtins, parameters, `self`/`this`/`cls` and
  booleans render in their group's colour but italic: extra structure without
  extra hues.
- **Diff *fills*, not recoloured text** — vimdiff rows get low-saturation
  tinted backgrounds while the code on them keeps its syntax highlighting
  (most schemes flood-recolour the whole line):

![hestia dark — vimdiff](img/diff-dark.png)

### Install

Requires Vim 8.2+ or any maintained Neovim. `termguicolors` is recommended
(exact colours); 256-colour terminals work via the built-in fallback.

**lazy.nvim**

```lua
{
  "dimitrios-git/hestia-themes",
  lazy = false,
  priority = 1000,
  config = function()
    vim.o.termguicolors = true
    vim.o.background = "dark" -- or "light"
    vim.cmd.colorscheme("hestia")
  end,
}
```

**vim-plug**

```vim
Plug 'dimitrios-git/hestia-themes'
```

```vim
set termguicolors
set background=dark   " or light
colorscheme hestia
```

**Vim native packages**

```sh
git clone https://github.com/dimitrios-git/hestia-themes \
    ~/.vim/pack/themes/start/hestia-themes
```

**Manual** — copy `colors/hestia.vim` into `~/.vim/colors/` (Vim) or
`~/.config/nvim/colors/` (Neovim).

### Palette

The ground is `#1a1a1a` (dark) / `#f5f5f5` (light), text `#e0e0e0` / `#1a1a1a`,
and the accent — cursor, statusline, selections — is the hestia violet
**`#7c3aed`** in both variants. The syntax hues:

| Role | Dark | Light |
|---|---|---|
| Keywords, operators | `#4a8fe4` | `#1c65bd` |
| Strings | `#32a148` | `#247534` |
| Functions | `#f840ac` | `#c50476` |
| Types | `#e0a020` | `#855f12` |
| Constants, numbers | `#ff4f38` | `#cb1600` |
| Preprocessor, imports, decorators | `#0cb2c0` | `#08717a` |
| Escapes, regex, special | `#9e77f7` | `#733af4` |
| Comments | `#8c8c8c` | `#626262` |
| Errors | `#d70000` | `#d70000` |

The green/magenta/coral/teal/purple family comes from
[thecodingidiot](https://thecodingidiot.com)'s Memphis brand accents; keyword
blue and type yellow are deliberate functional anchors (a warm/cool split code
needs to scan). Each hue is lightness-tuned per variant until it clears AA.

### More languages

<details>
<summary><b>TypeScript</b></summary>

![TypeScript, dark](img/ts-dark.png)
![TypeScript, light](img/ts-light.png)
</details>

<details>
<summary><b>Rust</b></summary>

![Rust, dark](img/rs-dark.png)
![Rust, light](img/rs-light.png)
</details>

<details>
<summary><b>Go</b></summary>

![Go, dark](img/go-dark.png)
![Go, light](img/go-light.png)
</details>

<details>
<summary><b>C</b></summary>

![C, dark](img/c-dark.png)
![C, light](img/c-light.png)
</details>

<details>
<summary><b>Lua</b></summary>

![Lua, dark](img/lua-dark.png)
![Lua, light](img/lua-light.png)
</details>

<details>
<summary><b>Shell</b></summary>

![Shell, dark](img/sh-dark.png)
![Shell, light](img/sh-light.png)
</details>

<details>
<summary><b>Markdown</b></summary>

![Markdown, dark](img/md-dark.png)
![Markdown, light](img/md-light.png)
</details>

<details>
<summary><b>vimdiff, light</b></summary>

![vimdiff, light](img/diff-light.png)
</details>

Screenshots are plain `vim` (no plugins) in [kitty](https://sw.kovidgoyal.net/kitty/)
with Lilex Nerd Font, shot headlessly by hestia's screenshot rig — just the
terminal surface, no desktop chrome around it. (Python is up top.)

## Contributing — the files are generated

The files here are **generated artifacts**, all but this README, the
screenshots and the licence texts: they are rendered from hestia's palette (the
single source of truth for the whole desktop — terminal, bat, VS Code, web code
blocks all render from the same tables; `palette.yml` here is a copy of it) and
written here as they were rendered. A tag of this repo is the palette version
stamped in the files; the tags up to `v0.13.0` are from when the repo held the
Vim colorscheme alone. The generator lives in the hestia desktop repo, which is
not public — so this repo is the themes' public home, but not where they are
authored.

- **Bug reports and suggestions**: issues are welcome here — this is the right
  place for them.
- **Colour changes**: are made upstream in hestia's palette and re-rendered, so
  a PR editing a generated file directly can't be merged — the next render
  would overwrite it. Open an issue describing the change instead.

## Attribution

- The palette's ancestor is **[wildcharm](https://github.com/vim/colorschemes)**
  by Maxim Kim — hestia's palette was originally derived from it, and this
  scheme preserves that lineage (with hestia's documented deviations: the
  violet accent, the Memphis-brand syntax re-anchor, AA-driven lifts).
- The fallback for terminals with fewer than 256 colours (the last block of
  `colors/hestia.vim`) is wildcharm's own, less six lines. wildcharm is
  distributed under the Vim license; its text is in
  [`LICENSES/vim.txt`](LICENSES/vim.txt).
- Syntax hues from **thecodingidiot**'s Memphis brand accents.
- Generated from the **hestia** desktop's palette, where the design decisions
  (and their reasoning) are logged.

## License

[GPL-3.0-or-later](LICENSE), same as hestia. The text of the Vim license, under
which wildcharm is distributed, is in [`LICENSES/vim.txt`](LICENSES/vim.txt).
