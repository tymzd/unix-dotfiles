# Dotfiles

Dotfiles for my personal riced Arch Linux setup.

Managed with GNU Stow.

---

## Personal Notes

### Usage

Dotfiles are managed in 2 separate directory trees: 1 for $HOME and 1 for root.
If I ever want to author some new configuration file, I do it in the files in
this repo itself, and then run the relevant `stow` command from below. If I
want to change an existing file, I can do so directly because `stow` symlinks
it to the files in this repo, so I can trust that whatever changes I make are
being version controlled. I just have to periodically commit and push changes
upstream whenever I remember (having Cron do this is probably more ideal).

```sh
git clone https://github.com/Tymotex/unix-dotfiles
cd unix-dotfiles

# Running this will 'push' all config in this tree to the $HOME directory.
stow --target=$HOME --dir . home-config

# If existing local files conflict, --adopt moves them *into* this repo
# (overwriting the repo's versions) and replaces them with symlinks.
# To forcefully overwrite local configs with this repo's versions (from a clean
# git working tree), adopt first and then restore:
stow --target=$HOME --adopt --dir . home-config && git restore .

# Or more simply:
cd home-config && stow .

# Running this will 'push' all config in this tree to the root directory.
# WARNING: --adopt moves existing files from / into this repo (overwriting the repo's files).
sudo stow --target=/ --dir . root-config
```

Or more conveniently, `.zshrc` defines a `syncdotfiles` helper (which skips stowing `second-brain` on `fuse.rclone` mounts and instead copies tracked `.obsidian/` configs directly, then runs `~/Scripts/detect_env.sh`; pass `--adopt` explicitly if needed):

```sh
syncdotfiles
```

### Hardware Setups

I maintain 3 distinct hardware setups with this single repository:

1.  **Personal Arch Setup**: My home machine running Hyprland (Wayland) and i3 (X11).
2.  **Corp Workstation**: Google workstation (`/google` exists) with a specific 3-monitor layout.
3.  **Corp Laptop**: Google laptop with a high-DPI 4K display and specific touchpad requirements.

The dotfiles handle these variations through intelligent detection:

- **ZSH**: `.zshrc` uses conditional logic to detect the environment. It checks if the user is `timzh` to load Google-specific tools and paths, and checks `$XDG_SESSION_TYPE` to set appropriate aliases for Wayland or X11.
- **i3 & Monitor Layouts**: A `detect_env.sh` script automatically symlinks machine-specific configurations (`config.personal`, `config.corp`, `config.laptop`) to `config.local`, and appropriate monitor scripts to `main.sh`.

### Personal Maintenance

Occasionally, run `pacman -Qqe > pkglist.txt` to update `pkglist.txt`, as instructed by https://wiki.archlinux.org/title/system_maintenance.

This list of packages can be restored by following the instructions at https://wiki.archlinux.org/title/Pacman/Tips_and_tricks#List_of_installed_packages.

### Special Dependencies

- `xborders` is being used to overwrite default i3 borders. I've moved the repo
  containing the `xborders` script to `Scripts/xborders` and set up an alias to
  it in ZSH.
- `i3-volume` is used to add a polybar module to display output volume.
