# Wonderprint-Orca — Linux fork for WonderMaker

Wonderprint-Orca is WonderMaker's slicing software for the **WonderMaker ZR,
ZR Ultra and ZR Ultra S** 3D printers. Wondermaker itself ships Wonderprint-Orca
only as Windows and macOS installers. This repository is our Linux fork,
maintained by [switch87](https://github.com/switch87) and based on
[Wondermaker/Wonderprint-Orca](https://github.com/Wondermaker/Wonderprint-Orca).

## What this fork changes

Our changes live on `main`:

- **Better ASA top surfaces on the ZR Ultra S**, from printing the same part
  side by side with a Bambu Lab H2S (same layer height, top-surface pattern,
  speed and acceleration):
  - `WonderMaker ASA @WonderMaker ZR Ultra S`: nozzle temperature and first
    layer 260 °C (was 270 °C), maximum part cooling fan 80 % (was 35 %); the
    chamber stays at 60 °C.
  - `0.20mm Standard @WonderMaker ZR Ultra`: monotonic internal solid infill
    instead of rectilinear, and minimum top-surface width 300 % instead of
    200 %, so the skin under the top layer is laid down evenly and narrow
    strips do not get their own top pattern.
  - The WonderMaker vendor profile version is bumped from `02.03.02.60` to
    `02.03.02.61`, so an existing profile directory picks the updated profiles
    up.
- **This README**, written for the Linux fork instead of copying the generic
  OrcaSlicer one.

Otherwise `main` tracks upstream. Branches in this fork are kept for pull
requests upstream; the changes meant for use are on `main`.

## Install on Linux

### Gentoo — `::snakebyte` overlay

Our Gentoo overlay installs the slicer with the WonderMaker profiles from our
profile set:

```sh
# /etc/portage/package.use/orcaslicer-bin
media-gfx/orcaslicer-bin wondermaker

emerge media-gfx/orcaslicer-bin
```

It comes from
[switch87/snakebyte-overlay](https://github.com/switch87/snakebyte-overlay),
installs into `/opt/orcaslicer-bin` and provides the `orca-slicer` command.

### Build from source

This fork builds on Linux with the build script in this repository:

```sh
./build_linux.sh -u    # install the system build dependencies (once)
./build_linux.sh -dsi  # download dependencies, build the slicer and AppImage
```

Run `./build_linux.sh -h` for the options (GCC or Clang, Docker/Podman
builds, ...).

## The complete WonderMaker profile set

The WonderMaker profiles in `resources/profiles/WonderMaker` here are the ones
that come with the source tree. Wondermaker's own Wonderprint-Orca installers
ship a much more complete set of printer, process and filament profiles (253
files instead of 122), and those are not in the upstream source repository.

We keep that set, with the ZR Ultra S refinements above, in
[switch87/orcaslicer-wondermaker-profiles](https://github.com/switch87/orcaslicer-wondermaker-profiles).
That repository has an `install.sh` for Linux. The Gentoo package above
installs the same set.

## Links

- Upstream Wonderprint-Orca: <https://github.com/Wondermaker/Wonderprint-Orca>
- WonderMaker profiles for Linux: <https://github.com/switch87/orcaslicer-wondermaker-profiles>
- Gentoo overlay: <https://github.com/switch87/snakebyte-overlay>

## License

Like Wonderprint-Orca, this fork is licensed under the GNU Affero General
Public License v3.0; see `LICENSE.txt`. Wonderprint-Orca and this fork are
built on OrcaSlicer. WonderMaker, Wonderprint-Orca, OrcaSlicer, Bambu Lab and
other names are trademarks of their respective owners; this fork is not
affiliated with Wondermaker or the OrcaSlicer project.
