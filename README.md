# Musicwell

Musicwell is a audio player and organiser, simple or fully customisable, with lyrics, radio,
Chromecast and Sonos. It plays your own music collection on Linux (MP3, FLAC, Ogg, Opus, M4A/AAC,
WAV and more), with album art, artist photos, synced lyrics and a visualizer.

Play it straight away: add your music folder and everything is there. Or unlock the window and put
the items where you want them — the album cover, the lyrics, the playback buttons, the seek bar,
the up next list — in the side panels, the panel across the top, the play bar or the top bar, at
any size. Switch between ready-made layouts (song list, albums, artists, vinyl record and more) or
save your own.

**Your music library**
- Song list with a column browser by artist, album, genre and year, like a classic jukebox
- Artist pages and all your albums as covers
- Ratings, likes, play counts and listening stats
- Smart search (for example artist=bowie year>1990) and custom columns from any tag
- Playlists, a play queue, shuffle and repeat

**Sound**
- 10- or 15-band equalizer with presets, gapless playback, crossfades
- Volume levelling with ReplayGain
- Media keys, the tray icon and your desktop's media controls (MPRIS)

**More than your own music**
- Internet radio with thousands of stations and what's playing now
- Lyrics, artist biographies, album covers and artist photos looked up for you
- Discover music like the song playing, and free music to stream
- Cast to Chromecast and play on Sonos speakers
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
