# Rice

<p align="center">
  <img src="screenshots/screenshot1.png" width="45%" />
  <img src="screenshots/screenshot2.png" width="45%" />
</p>

<!-- Bottom row: One image centered -->
<p align="center">
  <img src="screenshots/screenshot3.png" width="45%" />
</p>


## Packages and Tools

This Hyprland setup is based on a minimal (non-DE) installation of EndeavourOS.  
All packages are installed via:

```bash
sudo pacman -S <package-name>
```

---

## General System Tools

- `sddm` — Display manager used for user authentication and launching the Hyprland session.
- `networkmanager` — Background daemon for managing Wi-Fi and Ethernet connections.
- `tlp` — Power management utility (used here primarily for configuring battery charge thresholds).

---

## UI Components (Wayland Environment)

- `hyprland` — Wayland compositor.
- `hyprpaper` — Lightweight wallpaper daemon.
- `waybar` — Customizable status bar for Wayland compositors.
- `mako` — Wayland notification daemon.

---

## Core User Applications

- `nemo` — GTK-based graphical file manager.
- `kitty` — GPU-accelerated terminal emulator.
- `wofi` — Application launcher for Wayland.
- `network-manager-applet` — System tray GUI (used in Waybar) for managing network connections.
- `grim`, `slurp`, `swappy`, `hyprshot` — Screenshot stack for Wayland.
- `wl-clipboard` — Wayland clipboard utilities.
- `jq` — Command-line JSON processor (used for scripting and IPC parsing).
- `socat` — Socket relay utility (useful for automation and IPC).
- `xdg-desktop-portal-hyprland` — XDG Desktop Portal backend for Hyprland (required for screen sharing, Flatpak support, etc.).
- `hyprpolkitagent` — PolicyKit authentication agent for GUI privilege prompts.
- `fastfetch` — System information tool (primarily cosmetic).

---

## Fonts

- `ttf-jetbrains-mono-nerd`
- `ttf-firacode-nerd`

## Applying the Configuration Files

After installing the required packages, clone this repository into your home directory (`~`):

```bash
git clone <repo-url> ~/dotfiles
```

Once cloned, you have two options for applying the configuration files.

---

### Option 1 (Recommended): Create Symbolic Links

Create symlinks from the repository into your `~/.config` directory:

```bash
ln -s ~/dotfiles/<dir-name>/ ~/.config/<dir-name>
```

This keeps the actual configuration files inside the Git repository while `~/.config` simply references them.

**Advantages:**

- You can revert accidental changes using Git (`git restore`, `git reset`).
- You can pull updates from the repository (`git pull`) to receive new configuration changes.
- Your configuration remains centralized and version-controlled.

---

### Option 2: Copy the Files Directly

Alternatively, copy the configuration directories into `~/.config`:

```bash
cp -r ~/dotfiles/<dir-name>/ ~/.config/
```

This method works, but the copied files in `~/.config` will no longer be tracked by Git unless you manage them manually.

---

In general, using symbolic links is cleaner and more maintainable, especially if you plan to modify or update the configuration over time.