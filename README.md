# Pure-Apt RGB

A collection of Bash tools for searching for, inspecting, and installing packages on Debian-based Linux systems.

The project includes an interactive terminal menu plus standalone commands for common package-management tasks.

> [!NOTE]
> Pure-Apt is a personal utility that is still experimental. It uses `sudo` and can change system packages, so review commands and system changes before proceeding.

## Requirements

- Debian-based Linux, such as Ubuntu
- `apt`
- `aptitude`
- `sudo`
- A terminal with ANSI color support

## Quick start

Clone or download the project, open a terminal in the repository directory, and launch the interactive menu:

```bash
./pure-aptRGB-UI
```

The menu provides package search, information, installation, updates, and an installed-application listing.

## Standalone commands

### Search for packages

Run interactively:

```bash
./pure-aptRGB-search
```

Or pass a package name or search term:

```bash
./pure-aptRGB-search firefox
```

Results are written to `core/logs/search-apt.log` and a timestamped copy in `core/logs/`.

### Install packages

Run interactively:

```bash
./pure-aptRGB-install
```

Or pass one or more package names:

```bash
./pure-aptRGB-install firefox vlc
```

The standalone install command uses `sudo apt -y install`.

### Inspect package information

Run interactively:

```bash
./pure-aptRGB-info
```

Or pass a package name:

```bash
./pure-aptRGB-info firefox
```

Package information is written to `core/logs/info-apt.log` and a timestamped copy in `core/logs/`.

### Safe install

Run interactively:

```bash
./pure-aptRGB-safe-install
```

Or pass one or more package names:

```bash
./pure-aptRGB-safe-install firefox
```

This command currently uses `sudo apt install` and does not add dependency or breakage analysis. It is not a dry run.

## Repository layout

- `pure-aptRGB-UI` — interactive terminal menu
- `pure-aptRGB-search` — package search
- `pure-aptRGB-install` — package installation
- `pure-aptRGB-safe-install` — standard APT installation with prompting
- `pure-aptRGB-info` — package information
- `core/` — menu and implementation scripts
- `core/logs/` — search and package-information logs
- `install` — reserved placeholder script

## Troubleshooting

If a script cannot run, make sure it is executable:

```bash
chmod +x pure-aptRGB-*
chmod +x core/*.sh
```

Install the required package tools when missing:

```bash
sudo apt update
sudo apt install apt aptitude sudo
```

## Contact

- GitHub: [@jaikejennison](https://github.com/jaikejennison)
