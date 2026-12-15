---
title: Shell Scripting
description: Write your first Bash scripts - shebang, variables, quoting, if/for/while, exit codes, set -euo pipefail and ShellCheck.
sidebar:
  order: 5
---

A **shell script** is a text file full of commands that the shell runs in order. If you find yourself typing the same commands again and again, put them in a script. This page covers the Bash basics you need to write small, reliable scripts. It assumes you are comfortable running commands in a terminal.

## Your first script

Create a file called `hello.sh`:

```bash title="hello.sh"
#!/usr/bin/env bash
echo "Hello, $USER! Today is $(date +%A)."
```

Make it executable and run it:

```bash
chmod +x hello.sh
./hello.sh
```

The first line is the **shebang**. It tells the system which program should run the script. `#!/usr/bin/env bash` finds `bash` wherever it is installed; `#!/bin/bash` also works on all mainstream distros. Use Bash for the scripts on this page, since some features shown here do not exist in plain `sh`.

The `./` is needed because the current folder is not in your `PATH` (the list of folders the shell searches for commands).

## Variables

```bash
name="Tux"
count=3
echo "$name has $count fish"
today=$(date +%F)          # store a command's output
echo "Backup for $today"
```

Rules that trip people up:

- **No spaces around `=`.** `name = "Tux"` tries to run a command called `name`.
- Use `$name` or `${name}` to read a variable. The braces help when text follows: `"${name}_backup"`.
- `$(command)` runs a command and inserts its output.

Scripts can read arguments: `$1` is the first, `$2` the second, `$#` the number of arguments, and `"$@"` all of them.

## Quoting

Quoting is the most common source of shell bugs.

- **Double quotes** `"..."` keep text together as one word but still expand `$variables` and `$(commands)`.
- **Single quotes** `'...'` keep everything exactly as written. Nothing is expanded.
- **No quotes:** the shell splits the value on spaces and expands wildcards like `*`.

```bash
file="My Notes.txt"
rm $file      # WRONG: tries to delete "My" and "Notes.txt"
rm "$file"    # right: deletes "My Notes.txt"
```

**Rule of thumb: always put double quotes around variables**, like `"$file"` and `"$@"`, unless you have a specific reason not to.

## Conditions with if

```bash
if [[ -f "$HOME/.bashrc" ]]; then
    echo "You have a .bashrc"
elif [[ -d "$HOME/.config" ]]; then
    echo "No .bashrc, but you have a .config folder"
else
    echo "Neither found"
fi
```

`[[ ... ]]` is Bash's test command. The spaces inside the brackets are required. Common tests:

| Test | True when |
| --- | --- |
| `-f path` | A regular file exists |
| `-d path` | A directory exists |
| `-z "$var"` | The string is empty |
| `"$a" == "$b"` | Strings are equal |
| `"$a" != "$b"` | Strings are different |
| `$x -eq 5`, `-ne`, `-lt`, `-gt` | Number comparisons (equal, not equal, less than, greater than) |

## Loops

A `for` loop runs once per item:

```bash
for file in *.jpg; do
    echo "Found $file"
done

for i in {1..5}; do
    echo "Number $i"
done
```

A `while` loop runs while a condition is true. This is the standard way to read a file line by line:

```bash
while IFS= read -r line; do
    echo "Line: $line"
done < servers.txt
```

## Exit codes and $?

Every command finishes with an **exit code**: `0` means success, anything else means some kind of failure. The special variable `$?` holds the exit code of the last command:

```bash
grep -q "tux" /etc/passwd
echo $?        # 0 if found, 1 if not found
```

You can use a command directly in an `if`, which is cleaner than checking `$?`:

```bash
if ping -c 1 -W 2 example.com > /dev/null; then
    echo "Online"
else
    echo "Offline"
fi
```

Your own script can report success or failure with `exit 0` or `exit 1`. Then other scripts, cron jobs and systemd can tell whether it worked.

You can also chain commands: `a && b` runs `b` only if `a` succeeded, and `a || b` runs `b` only if `a` failed.

## Safer scripts: set -euo pipefail

By default, Bash keeps going after a command fails, which can cause damage. Many people start scripts with:

```bash
set -euo pipefail
```

- `-e`: exit as soon as a command fails.
- `-u`: treat use of an unset variable as an error (catches typos like `$fiel`).
- `-o pipefail`: a pipeline like `a | b` fails if **any** part fails, not just the last one.

:::caution[It is a safety net, not a guarantee]
`set -e` has surprising exceptions. It does not trigger for commands inside an `if` condition or on the left of `&&` or `||`, and it behaves unexpectedly inside functions called from such places. Some commands also "fail" normally: `grep` exits with `1` when it finds nothing, which would stop your script. Handle those explicitly, for example `grep "x" file || true`. Treat these options as a helpful default, and still check the results of important commands yourself.
:::

## Check your scripts with ShellCheck

[ShellCheck](https://www.shellcheck.net/) is a FOSS tool that finds common bugs in shell scripts, such as missing quotes, and explains how to fix each one. Install it from your package manager (the package is `shellcheck` on Debian/Ubuntu and Arch, and `ShellCheck` on Fedora) and run:

```bash
shellcheck myscript.sh
```

Most editors can run it automatically as you type. Use it on every script.

## A useful example: back up a folder

This script makes a dated, compressed archive of a folder and deletes archives older than 14 days.

```bash title="backup-folder.sh"
#!/usr/bin/env bash
set -euo pipefail

# Usage: ./backup-folder.sh SOURCE_DIR DEST_DIR
if [[ $# -ne 2 ]]; then
    echo "Usage: $0 SOURCE_DIR DEST_DIR" >&2
    exit 1
fi

source_dir="$1"
dest_dir="$2"
keep_days=14

if [[ ! -d "$source_dir" ]]; then
    echo "Error: $source_dir is not a directory" >&2
    exit 1
fi

mkdir -p "$dest_dir"

archive="$dest_dir/$(basename "$source_dir")-$(date +%F_%H%M).tar.gz"
tar -czf "$archive" -C "$(dirname "$source_dir")" "$(basename "$source_dir")"
echo "Created $archive"

# Delete old archives made by this script
find "$dest_dir" -name "$(basename "$source_dir")-*.tar.gz" -type f -mtime +"$keep_days" -print -delete
```

Run it with:

```bash
./backup-folder.sh ~/Documents /mnt/usb/backups
```

What it shows: argument checks, quoted variables, error messages to standard error (`>&2`), a non-zero exit code on failure, and command substitution. The `find ... -delete` line deletes files, so test it first with `-print` alone.

:::caution
Any script that deletes files deserves care. Run it on test folders first, and double-check variables are not empty. With `set -u`, an unset variable stops the script instead of turning a path like `"$dir/"` into `/`.
:::

For real backups with encryption and history, see [Backups and Maintenance](/self-hosting/backups-and-maintenance/).

## Learn more

- `man bash` and `help` (for example `help test`)
- [GNU Bash manual](https://www.gnu.org/software/bash/manual/)
- [ShellCheck wiki](https://github.com/koalaman/shellcheck/wiki): an explanation of every warning

## See also

- [Text Editors](/dev-tools/text-editors/)
- [Git Basics](/dev-tools/git-basics/)
