---
title: Developer Tools
description: An introduction to the everyday tools of programming on Linux, including Git, SSH keys, text editors and shell scripts.
sidebar:
  order: 1
---

Whether you want to write code, contribute to open source, manage a server or just automate boring tasks, a few tools come up again and again. This section introduces them from the ground up. You do not need any programming experience to start.

## The core toolkit

- **Version control (Git).** Git records every change to a project, so you can go back in time, work on ideas in parallel and collaborate with others. Almost every open source project uses it.
- **SSH keys.** A secure way to prove who you are to GitHub, GitLab, Codeberg and servers, without typing passwords.
- **A text editor.** Code, config files and notes are all plain text. A good editor makes working with them pleasant. On a server, you need to know at least one terminal editor.
- **The shell.** Bash and other shells are not only for typing commands one at a time. A short script can automate a task you do every day.

## Where to start

If you are new, read the pages in order:

1. Learn a terminal editor first, so you can edit config files: start with **nano**.
2. Learn the Git basics and make a repository for your own notes or dotfiles (config files).
3. Set up SSH keys so pushing to GitHub or Codeberg is easy.
4. Write your first shell script to automate something small.

You will also want to be comfortable with the command line. See the [Linux section](/linux/) if you are not yet.

## In this section

- [Git Basics](/dev-tools/git-basics/): configure Git, commit, branch, push, open a pull request and undo mistakes safely
- [SSH Keys for Git](/dev-tools/ssh-keys-for-git/): create an ed25519 key, add it to GitHub and sign your commits
- [Text Editors](/dev-tools/text-editors/): nano, Vim, Neovim, VS Code vs VSCodium, Emacs and graphical editors
- [Shell Scripting](/dev-tools/shell-scripting/): variables, quoting, loops, exit codes and writing safer Bash scripts

## See also

- [Contributing to Open Source](/foss/contributing-to-open-source/)
- [Self-Hosting](/self-hosting/)
