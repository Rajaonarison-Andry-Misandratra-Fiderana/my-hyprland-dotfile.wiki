Welcome to the my-hyprland-dotfile wiki!

---

# 🏠 Home

![Platform](https://img.shields.io/badge/Platform-ArchLinux-blue) ![Shell](https://img.shields.io/badge/Shell-Bash-yellow) ![Status](https://img.shields.io/badge/Status-Active-green)

Welcome to the **Arch Linux Hyprland Installer Wiki**!

This project automates the setup of a **desktop/gaming environment** on Arch Linux with Hyprland.

**Navigation:**

* [Installation](Installation)
* [Available Packs](Packs)
* [Configuration](Configuration)
* [AUR Packages](AUR)
* [Gaming Pack](Gaming-Pack)
* [Notes & Tips](Notes)
* [Contribution](Contribution)

---

# 📦 Installation

## Prerequisites

* Arch Linux updated
* Sudo access
* Internet connection
* `base-devel` and `git` installed

## Steps

### Download

```bash
git clone <repo_url>
cd <repo_folder>
chmod +x install.sh
```

### Run

```bash
./install.sh
```

The script will prompt you to:

1. Enable automatic Hyprland launch on TTY1
2. Install Zen Browser (optional)
3. Install the Gaming Pack (optional: Heroic, Proton GE, Gamescope, Gamemode)

---

# 🗂 Available Packs

### Hyprland Pack

* `hyprland`, `hyprpaper`, `hyprlock`, `waybar`, `nwg-look` …
* Utilities: `fastfetch`, `jq`, `obsidian`, `bpftune-git`

### System Tools Pack

* `udiskie`, `pamixer`

### Thunar Pack

* `thunar`, `tumbler`, `ffmpegthumbnailer`, `gvfs`, `gvfs-mtp`

### Fonts & Icons Pack

* `ttf-jetbrains-mono-nerd`, `ttf-font-awesome`
* Optional: local fonts from `./fonts`

### Network Pack

* `bluez`, `bluez-utils`, `rfkill`, `networkmanager`, `network-manager-applet`, `blueman`
* Automatically enables Bluetooth and NetworkManager

---

# ⚙️ Configuration

The script applies:

* Creation of `~/.config` and `~/.config/fastfetch`
* Copying fonts/icons to `/usr/share/fonts/TTF` and `/usr/share/icons`
* Installation of Oh-My-Bash
* Executable permissions on Hyprland scripts
* Adds `fastfetch` and aliases to `~/.bashrc`

Idempotent: running multiple times will **not duplicate configuration**.

---

# 🐙 AUR Packages

* `walker-bin`
* `elephant-bin`
* `elephant-providerlist-bin`
* `elephant-desktopapplications-bin`
* Optional: `zen-browser-bin`

Installed via `yay` automatically if chosen during prompts.

---

# 🎮 Gaming Pack

Optional install, includes:

* `heroic-games-launcher-bin`
* `proton-ge-custom-bin`
* `gamescope`
* `gamemode`

Prompted during installation. Skipped if the user chooses “No”.

---

# 📝 Notes & Tips

* Zen Browser and Gaming Pack are optional
* `bpftune-git` included for advanced tuning, not mandatory for desktop/gaming
* Script designed for **desktop/gaming setups**, but flexible for customization
* Idempotent and safe for multiple executions

---

# 🤝 Contribution

* Fork the repo
* Create a branch:

```bash
git checkout -b feature/my-feature
```

* Commit your changes:

```bash
git commit -m "Add some feature"
```

* Push to your fork:

```bash
git push origin feature/my-feature
```

* Open a Pull Request

---

# 📄 License

MIT License – see `LICENSE.md`

---


