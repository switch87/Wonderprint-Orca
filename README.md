# Wonderprint-Orca — Linux fork for WonderMaker

This is our Linux fork of [Wondermaker/Wonderprint-Orca](https://github.com/Wondermaker/Wonderprint-Orca),
WonderMaker's edition of [OrcaSlicer](https://github.com/OrcaSlicer/OrcaSlicer)
for the **WonderMaker ZR, ZR Ultra and ZR Ultra S** 3D printers.

Wondermaker ships Wonderprint-Orca only as Windows and macOS installers; there
is no Linux build from upstream. This fork keeps a Linux-buildable tree with
our own changes on `main`. It is maintained by
[switch87](https://github.com/switch87) and is not affiliated with Wondermaker
or the OrcaSlicer project.

## What this fork changes

Compared with `Wondermaker/Wonderprint-Orca` `main`, the changes we keep here
on `main` are:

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
    `02.03.02.61`, so an existing OrcaSlicer data directory picks the updated
    profiles up.
- **This README**, written for the fork instead of copying OrcaSlicer's
  generic one.

Otherwise `main` tracks upstream. Branches in this fork are kept for pull
requests upstream; the changes meant for use are on `main`.

## The complete WonderMaker profile set

The profiles in `resources/profiles/WonderMaker` here are the ones built into
OrcaSlicer's source tree. Wondermaker's own Wonderprint-Orca installers ship a
much more complete set of printer, process and filament profiles (253 files
instead of 122), and those are not in the upstream source repository.

We keep that set, with the ZR Ultra S refinements above, in:

**[switch87/orcaslicer-wondermaker-profiles](https://github.com/switch87/orcaslicer-wondermaker-profiles)**

That repository has an `install.sh` for a normal OrcaSlicer on any Linux
distribution (package, AppImage or Flatpak).

### On Gentoo

The `::snakebyte` overlay installs the official OrcaSlicer Linux AppImage with
those WonderMaker profiles:

```sh
# /etc/portage/package.use/orcaslicer-bin
media-gfx/orcaslicer-bin wondermaker
```

`media-gfx/orcaslicer-bin` with `USE=wondermaker` from
[switch87/snakebyte-overlay](https://github.com/switch87/snakebyte-overlay)
installs into `/opt/orcaslicer-bin` and provides the `orca-slicer` command.

## Building on Linux

This tree is OrcaSlicer's source, so the upstream Linux build script works
here too. From the repository root:

```sh
./build_linux.sh -u    # install system build dependencies (once)
./build_linux.sh -dsi  # download dependencies, build OrcaSlicer and AppImage
```

See `./build_linux.sh -h` for the options (GCC or Clang, Docker/Podman
builds, ...) and the [OrcaSlicer wiki](https://www.orcaslicer.com/wiki) for
general documentation and calibration guides. Wondermaker's own downloads
(Windows and macOS only) are on the
[Wonderprint-Orca releases page](https://github.com/Wondermaker/Wonderprint-Orca/releases).

## Links

- Upstream Wonderprint-Orca: <https://github.com/Wondermaker/Wonderprint-Orca>
- OrcaSlicer: <https://github.com/OrcaSlicer/OrcaSlicer> · <https://www.orcaslicer.com/>
- WonderMaker profiles for Linux: <https://github.com/switch87/orcaslicer-wondermaker-profiles>
- Gentoo overlay: <https://github.com/switch87/snakebyte-overlay>

## License

Like OrcaSlicer and Wonderprint-Orca, this fork is licensed under the GNU
Affero General Public License v3.0; see `LICENSE.txt`. WonderMaker,
Wonderprint-Orca, OrcaSlicer, Bambu Lab and other names are trademarks of
their respective owners.
