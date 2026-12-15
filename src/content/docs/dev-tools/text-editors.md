---
title: Text Editors
description: A beginner's guide to Linux text editors - nano, a Vim survival guide, Neovim, VS Code vs VSCodium, Emacs, Kate and GNOME Text Editor.
sidebar:
  order: 4
---

On Linux, almost everything is configured with plain text files, and code is plain text too. Sooner or later you will need to edit a file in a terminal, maybe over SSH on a server with no graphical desktop. This page helps you pick an editor and, just as importantly, tells you how to get out of Vim.

## nano: start here

**nano** is a small, friendly terminal editor. It is installed by default on Debian, Ubuntu and Fedora (on Arch, `sudo pacman -S nano`). The main shortcuts are always shown at the bottom of the screen.

```bash
nano notes.txt
sudo nano /etc/hosts      # editing a system file needs root
```

In nano's help bar, `^` means **Ctrl** and `M-` means **Alt**.

| Action | Keys |
| --- | --- |
| Save ("Write Out") | `Ctrl+O`, then `Enter` |
| Exit | `Ctrl+X` (asks to save if needed) |
| Search ("Where Is") | `Ctrl+W` |
| Cut the current line | `Ctrl+K` |
| Paste | `Ctrl+U` |
| Undo / redo | `Alt+U` / `Alt+E` |
| Show help | `Ctrl+G` |

nano is all you need for editing config files. There is no shame in using it forever.

:::tip[Pick your default editor]
Commands like `git commit`, `crontab -e` and `sudoedit` open the editor named in the `EDITOR` variable. Add `export EDITOR=nano` (or `vim`, `nvim`...) to your `~/.bashrc`. On Debian and Ubuntu, `sudo update-alternatives --config editor` sets the system-wide default too.
:::

## Vim: a survival guide

**Vim** (and its ancestor vi) is on nearly every Unix-like system, so you will end up in it eventually, often by accident when Git opens it for a commit message. Vim is **modal**: keys do different things depending on the mode.

- **Normal mode** (where you start): keys are commands. Typing letters does **not** insert text.
- **Insert mode**: keys type text, like a normal editor.
- **Command-line mode**: commands that start with `:`, typed at the bottom of the screen.

The survival kit:

| I want to... | Press |
| --- | --- |
| Start typing text | `i` (insert mode) |
| Stop typing, back to normal mode | `Esc` |
| Save | `Esc`, then `:w` and `Enter` |
| Save and quit | `Esc`, then `:wq` and `Enter` |
| Quit without saving | `Esc`, then `:q!` and `Enter` |
| Undo / redo | `u` / `Ctrl+R` (in normal mode) |
| Search for "word" | `/word` then `Enter`; `n` for next match |
| Delete the current line | `dd` |

**If you are stuck, press `Esc` a couple of times, then type `:q!` and Enter.** That quits without saving anything.

Want to actually learn Vim? Run `vimtutor` in a terminal. It is a 30-minute interactive lesson that comes with Vim. Once the basics click, many people find Vim's editing very fast. On minimal systems, `vi` may be a small version of Vim with fewer features, but the survival kit above still works.

## Neovim

[Neovim](https://neovim.io/) is a modern fork of Vim. The keys and modes are the same, so everything above applies. Its differences:

- Configuration in **Lua** (`~/.config/nvim/init.lua`), as well as Vimscript.
- A built-in **LSP** (Language Server Protocol) client, which gives you IDE features like autocomplete, go-to-definition and error checking.
- A large plugin ecosystem.

Run it with `nvim`. Configuring it from scratch can take a while. The [kickstart.nvim](https://github.com/nvim-lua/kickstart.nvim) project is a small, well-commented starting config that explains each part.

## VS Code vs VSCodium

**Visual Studio Code** is a popular graphical editor from Microsoft, with a huge extension library. It is a good choice for beginners: it has a file browser, built-in Git support and a terminal panel.

There is one catch for FOSS fans. The VS Code **source code** ("Code - OSS") is MIT-licensed, but the **build Microsoft distributes** is released under a proprietary license and sends telemetry (usage data) to Microsoft by default.

[VSCodium](https://vscodium.com/) is a community build of the same source code, without Microsoft's branding and telemetry, under the MIT license. It looks and works almost the same. Differences to know:

- VSCodium uses the **Open VSX** extension registry instead of Microsoft's marketplace, whose terms only allow Microsoft products to use it. Most popular extensions are on Open VSX.
- Some Microsoft extensions (for example Remote - SSH, Pylance and Live Share) are licensed only for use with Microsoft's VS Code and are not available or do not work in VSCodium. FOSS alternatives exist for many of them.

VSCodium is available as a Flatpak on Flathub and in its own repositories for Debian/Ubuntu and Fedora (see its website). On Arch, the official `code` package is a build of Code - OSS.

## Emacs

[GNU Emacs](https://www.gnu.org/software/emacs/) is one of the oldest and most extensible editors around. It is programmable in Emacs Lisp, and people use it for code, notes, email and much more. Its **Org mode** is a powerful plain-text system for notes, to-do lists and documents. Emacs has its own key style: `Ctrl+X Ctrl+S` saves and `Ctrl+X Ctrl+C` quits. It takes time to learn; ready-made configurations such as Doom Emacs and Spacemacs can help (Spacemacs and Doom also offer Vim-style keys).

## Graphical editors for your desktop

If you just want a normal window with menus:

- **Kate** (KDE): a powerful but approachable editor, with tabs, split views, a built-in terminal and LSP support for many languages.
- **GNOME Text Editor**: the simple default editor on GNOME desktops. Great for notes and quick edits.

Both are FOSS and usually preinstalled on their desktops (or a quick install from your package manager or Flathub).

## Which one should I use?

- **Editing config files, especially over SSH:** nano. Learn the Vim survival kit too.
- **Learning to code on your desktop:** VSCodium (or VS Code) or Kate.
- **You enjoy tinkering and want a tool for life:** Neovim or Emacs. Expect a learning curve; it pays off.

The best editor is the one you are comfortable in. Try a few.

## See also

- [Git Basics](/dev-tools/git-basics/)
- [Shell Scripting](/dev-tools/shell-scripting/)
- [Linux](/linux/)
