![SONDER](.github/banner-cursors.png?raw=true "SONDER Banner")
=======
# SONDER Cursors
> Completely automated rendering and multi-resolution Xcursor generation written in Bash.

> Requires `blender`, `magick` (ImageMagick), and `xcursorgen`.

- Includes presets for **29 colors** (base cursor is bright orange; all color modulations are relative to it).
- Bundles **24, 32, 48, 64, and 96px** into each multi-resolution Xcursor theme (`cursors/SONDER-<Color>`).
- Supports choosing between the **default** loading cursors (`progress` = animated flip, `wait` = three-dot circle) or using the **animated flip** (or **circle**) cursor for all loading states.

## Getting Started
```bash
git clone https://github.com/Smiley-McSmiles/SONDER-Cursors
cd SONDER-Cursors
chmod +x render install-cursors
./render
./install-cursors
```

## Render Options
```bash
./render [OPTIONS]
```
- `-c, --colors <list>` — Comma-separated colors to build (default: `all`)
- `-r, --resolution <size>` — `all` (multi-res `24,32,48,64,96`) | `24` | `32` | `48` | `64` | `96` (default: `all`)
- `-l, --loading <style>` — `default` | `flip` (animated flip for all loading cursors) | `circle` (three-dot circle for all loading cursors). Prompted interactively if omitted.
- `-s, --skip-blender` — Skip Blender rendering and reuse existing PNGs in `raw/`
- `--clean` — Remove `raw/`, `colors/`, and `cursors/` before building
- `--keep-colors` — Keep intermediate modulated PNGs in `colors/` after building
- `-j, --jobs <N>` — Number of parallel jobs (default: CPU core count)

## Install Options
```bash
./install-cursors [OPTIONS]
```
- `--local` — Install to `~/.local/share/icons` (default, no `sudo` required)
- `--system` — Install to `/usr/share/icons` (uses `sudo`)
- `-r, --resolution <size>` — `all` (multi-res) | `24` | `32` | `48` | `64` | `96`
- `-c, --colors <list>` — Comma-separated colors to install, or `all`
- `-l, --loading <style>` — `default` | `flip` | `circle`
- `--uninstall` — Remove installed `SONDER-*` themes from the target directory

## Available Colors (29)
`Orange`, `Orange-Pastel`, `Orange-Dark`, `White`, `Grey-25`, `Grey-50`, `Grey-75`, `Black`, `Blue`, `Blue-Pastel`, `Blue-Dark`, `Green`, `Green-Pastel`, `Green-Dark`, `Yellow`, `Yellow-Pastel`, `Yellow-Dark`, `Pink`, `Pink-Pastel`, `Pink-Dark`, `Purple`, `Purple-Pastel`, `Purple-Dark`, `Red`, `Red-Pastel`, `Red-Dark`, `Mint`, `Cyan`, `Teal`

### License

This project is licensed under the [GPL V3.0 License](https://github.com/Smiley-McSmiles/SONDER-Cursors/blob/main/LICENSE).
