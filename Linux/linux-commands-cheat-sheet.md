# Linux Commands Cheat Sheet

A quick reference for Ubuntu/Bash basics: how a command travels from the terminal to the kernel, how to read a command line, paths, and the first twelve commands every session starts with.

Distilled from the public 5-page *Linux Commands Cheat Sheet* (EzTechExplains, post #142) — see [Source](#source).

## Contents

- [1. Linux Terminal Fundamentals](#1-linux-terminal-fundamentals)
- [2. Command Reference — 001 to 012](#2-command-reference--001-to-012)
- [3. Paths and the Working Directory](#3-paths-and-the-working-directory)
- [4. File and Directory Commands (preview)](#4-file-and-directory-commands-preview)
- [Practice Workspace](#practice-workspace)

---

## 1. Linux Terminal Fundamentals

Three layers are involved in every command you type:

- **Terminal emulator** — the window where you type text commands (input).
- **Bash** — the *shell* that interprets those commands (the operation).
- **Linux kernel** — the operating system itself; many of the utilities you call come from GNU or other packages (the system call).

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#e1f5fe', 'primaryTextColor': '#0d47a1', 'primaryBorderColor': '#01579b', 'lineColor': '#37474f', 'secondaryColor': '#fff3e0', 'tertiaryColor': '#ffffff' }}}%%
flowchart LR
    A["Terminal emulator<br/>input"] -->|"1. command"| B["Bash shell<br/>interpreter"]
    B -->|"2. system call"| C["Linux kernel"]
```

An OS manages memory, processes, files and devices — the terminal is just how you *ask* it to.

### How to read a shell command

```
command [options] [arguments]

ls -la ~/studynotes-lab
```

- `ls` — the command
- `-l` and `-a` — option flags
- `~/studynotes-lab` — argument (here, a path)

Commands write to **stdout** and **stderr**, and read from **stdin**. An **exit code of `0`** usually means success.

> Terminal output is not always universal. Home paths, package availability, filenames, timestamps and OS tooling vary — treat sample output as illustrative, not literal.

---

## 2. Command Reference — 001 to 012

| # | Command | Purpose | Syntax | Example | Notes |
|---|---------|---------|--------|---------|-------|
| 001 | `pwd` | Print the working directory | `pwd` | `pwd` | Read-only; changes nothing on disk |
| 002 | `ls` | List files and directories | `ls [options] [path]` | `ls -la notes/` | `-a` shows hidden names, `-l` adds details |
| 003 | `cd` | Change the shell's working directory | `cd [directory]` | `cd ~/studynotes-lab` | `cd -` returns to the previous directory |
| 004 | `tree` | Show nested directories | `tree [path]` | `tree ~/studynotes-lab` | May need `sudo apt install tree` |
| 005 | `clear` | Clear the terminal display | `clear` | `clear` | Does **not** delete command history |
| 006 | `history` | Show Bash command history | `history` | `history` | Behaviour depends on shell settings |
| 007 | `man` | Read installed manual pages | `man command` | `man ls` | Some minimal images omit man pages |
| 008 | `help` | Read Bash **builtin** usage | `help [builtin]` | `help cd` | Primarily for shell builtins |
| 009 | `--help` | Request a program's usage text | `program --help` | `grep --help` | Not every tool implements `--help` |
| 010 | `type` | Identify a command's kind and location | `type name` | `type cd` | Can report builtins, functions and paths |
| 011 | `which` | Search `PATH` for an executable | `which name` | `which grep` | `type` or `command -v` is better for builtins |
| 012 | `command -v` | Discover how a name resolves | `command -v name` | `command -v curl` | Portable shell builtin |

### Getting help: which one to reach for

| You want… | Use |
|-----------|-----|
| Bash builtins (`cd`, `echo`, `type`) | `help <builtin>` |
| Any program's own usage text | `<program> --help` |
| Full documentation for an installed program | `man <program>` |
| To know *what* a name will run | `type <name>` / `command -v <name>` |
| To locate an executable on `PATH` | `which <name>` |

---

## 3. Paths and the Working Directory

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#e1f5fe', 'primaryTextColor': '#0d47a1', 'primaryBorderColor': '#01579b', 'lineColor': '#37474f', 'secondaryColor': '#fff3e0', 'tertiaryColor': '#ffffff' }}}%%
flowchart LR
    A["Home directory<br/>~"] --> B["notes/ folder<br/>~/studynotes-lab/notes"]
    B --> C["python.txt file<br/>~/studynotes-lab/notes/python.txt"]
```

- **Absolute** paths start at the root: `/`.
- **Relative** paths start at the current directory.
- `~` = home directory, `.` = current directory, `..` = parent directory.
- Linux filenames are usually **case-sensitive**: `Python.txt` and `python.txt` are different files.

### Demonstration: path components

```bash
cd ~/studynotes-lab
pwd
printf "%s\n" notes/../notes
```

Illustrative output:

```
/home/<user>/studynotes-lab
notes/../notes
```

The printed home prefix depends on the user. The relative path resolves back to the `notes` directory after `..` is applied.

---

## 4. File and Directory Commands (preview)

The next section of the source covers file and directory commands. Its opening caution is worth keeping in mind throughout:

> File commands are powerful. Build and use the disposable `StudyNotes` directory; review your location with `pwd` before any move or removal.

*(Pages 6 onward are not included in the Facebook post, so that section is not covered here.)*

---

## Practice Workspace

Safe sandbox so nothing touches real files:

```bash
mkdir -p ~/studynotes-lab/notes
cd ~/studynotes-lab/notes
touch python.txt
pwd                      # confirm where you are
tree ~/studynotes-lab    # needs: sudo apt install tree
```

---

## Source

- Facebook post "🐧 Linux Commands Cheat Sheet — 118…" by **Ez Tech Explains** (post #142, Operating Systems series): <https://www.facebook.com/permalink.php?story_fbid=pfbid08EGStY6eRrcDuYiFzTg2BEo4baG1ofngBYEpJAwZCDT67p7LeJD6XQZEcap1LRrTl&id=61576640600314>

## Related

- [Linux Mint Migration Guide](Guides/Linux-Mint-Migration-Guide.md) — moving a Windows dev setup to Linux Mint
- [Ping a VM by hostname](../Linux/ping-vm-by-hostname.md) — mDNS resolution for Linux VMs
