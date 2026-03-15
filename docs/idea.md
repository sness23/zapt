# zapt — A Safer apt Wrapper

## Problem

When installing packages with `apt`, dependency resolution sometimes proposes removing critical system packages as a side effect. A user requests a seemingly innocent install and `apt` silently plans to remove `gdm3`, `gnome-shell`, `pipewire`, `pulseaudio`, `xorg`, or other foundational packages — breaking the entire desktop environment.

### Real-world example

Running this install command:

```
sudo apt install alsa-ucm-conf alsa-utils audacity bluez brltty default-jre espeak-ng ...
```

…caused `apt` to propose removing **80+ packages** including `gdm3`, `gnome-shell`, `gnome-control-center`, `pipewire`, `pulseaudio`, `wine`, `nvidia-visual-profiler`, `i3`, `mplayer`, `mpv`, and many core audio/video libraries. Catching this before confirmation was pure luck.

## Solution

`zapt` is a Python wrapper around `apt install` that runs a dry-run first, inspects the proposed changes, and **blocks execution** if any protected packages would be removed. The user must pass `--force` to override.

## Key Features

- **Protected package list** — a built-in default list of essential packages (desktop environment, display manager, audio stack, window managers) plus a user-editable config file (`~/.config/zapt/protected.list`) for custom additions. Exact package names only (no globs).
- **Dry-run interception** — before any real install, `zapt` runs `apt install --dry-run`, parses the output, and checks proposed removals against the protected list.
- **Hard block with `--force` override** — if a protected package would be removed, `zapt` prints a warning listing the endangered packages and exits. The user must explicitly rerun with `--force` to proceed. No interactive prompt.
- **Clear reporting** — shows exactly which protected packages are at risk, so the user can make an informed decision.
- **Transparent passthrough** — for safe installs (no protected removals), behaves exactly like `apt install` with no extra friction.
- **apt alias** — optionally alias `apt` to `zapt` in your shell so you get protection automatically without changing habits.

## Scope

- Wraps `apt install` only — all other `apt` subcommands are passed through directly.
- Written in Python (single standalone script).
- Default protected list covers: display managers (`gdm3`, `sddm`, `lightdm`), desktop shells (`gnome-shell`, `plasma-desktop`), window managers (`i3`, `sway`), audio stack (`pipewire`, `pulseaudio`, `alsa-utils`), X11/Wayland core (`xorg`, `xserver-xorg`), and other commonly-nuked essentials.

## Installation

Single script installed to `/usr/sness/bin/zapt`. Add shell alias for seamless protection:

```bash
# Add to ~/.bashrc or ~/.zshrc
alias apt='zapt'
```

## Usage

```bash
# Normal install — zapt checks safety, then runs apt
zapt install some-package

# If zapt blocks due to protected removals — rerun with --force
zapt install some-package --force

# List protected packages (built-in + user config)
zapt --list-protected

# All non-install subcommands pass through to apt unchanged
zapt update
zapt upgrade
```

## Tech Details

- Language: Python (single standalone script, no dependencies beyond stdlib)
- Install path: `/usr/sness/bin/zapt`
- Source: `/home/sness/github/sness23/zapt/zapt`
- Config: `~/.config/zapt/protected.list` (one package name per line, optional)
- Mechanism: parses output of `apt install --dry-run` to extract `Remv` lines
- sudo: invoked internally — user runs `zapt install foo`, not `sudo zapt install foo`
- On block: prints warning with red highlighted package names, exits non-zero. No interactive prompt, no logging.
