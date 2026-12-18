# Musicwell

A simple or fully customisable music player for Linux, for those who either want a straightforward player or those who like to fully arrange and customise, with full control over layouts and music management.

*Musicwell used to be called Listenwell (and before that, Tunewell).* The first time Musicwell starts it
brings everything over from Listenwell (or Tunewell): settings, your library with its ratings, play counts,
history and playlists, radio favourites, your layouts and the downloaded covers, photos, lyrics and waveforms.
Saved `.listenwell-eq` / `.tunewell-eq` presets and `.listenwell-layout` / `.tunewell-layout` files still
import.

Press **F1** (or *About Musicwell* in Settings or the tray menu) for credits and licences, and system details to copy into a bug report — including any
recent problems (also kept in `~/.cache/musicwell/errors.log`, on Windows
`%LOCALAPPDATA%\Musicwell\Cache\errors.log`) and, for the selected song, its year,
original year, decade and date tags. See **When something goes wrong** below for the log. The first release
was 1.0; each update adds one to the second number.

## Get it

**Snap Store:**

```bash
sudo snap install musicwell
```

or search for Musicwell in your software centre. For music on other drives (under `/media` or `/mnt`), allow
it once with `sudo snap connect musicwell:removable-media`. The snap keeps its own settings and library
(in `~/snap/musicwell`), separate from the AppImage's.

**AppImage** (no install): download `Musicwell-x86_64.AppImage` from the
[releases page](https://github.com/bobwellapps/musicwell/releases), then:

```bash
chmod +x Musicwell-x86_64.AppImage
./Musicwell-x86_64.AppImage
```

**From source** (Python 3.10+):

```bash
pip install --user .          # installs Musicwell and what it needs (PySide6, mutagen, numpy, ...)
musicwell                     # or: python3 -m musicwell
musicwell ~/Music             # adds a folder on first launch
```

## Licence

Musicwell is free software: you can redistribute it and/or modify it under the terms of the **GNU General
Public License, version 3 or (at your option) any later version** (`GPL-3.0-or-later`), as published by the Free
Software Foundation. It comes with **no warranty**. The full text is in [`LICENSE`](LICENSE).

The **Musicwell name and icon** are not covered by that licence: they may not be used for other projects,
including modified versions (forks). If you publish your own version, give it a different name and icon.

Musicwell is built on free software — Python, Qt and PySide6, FFmpeg, Mutagen, NumPy, PyChromecast, SoCo and
others — each under its own licence. **About (F1) → Credits** lists them; **Licences…** there opens
[`licenses/THIRD-PARTY-NOTICES.md`](licenses/THIRD-PARTY-NOTICES.md), with every component, its licence and
where to get the source, and the full licence texts beside it (in the AppImage: `opt/musicwell/licenses`).
