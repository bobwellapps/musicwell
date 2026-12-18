<p align="center"><img src="docs/images/banner.png" alt="Musicwell" width="100%"></p>

# Musicwell

**A music player and organiser for Linux**, as simple or as fully customisable as you like:
use it as a straightforward player, or arrange every item exactly where you want it. With
lyrics, internet radio, Chromecast and Sonos.

[![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-black.svg)](https://snapcraft.io/musicwell)

<p align="center">
<img width="32%" alt="The Default layout" src="docs/images/screenshot-default.png" />
<img width="32%" alt="The Albums layout" src="docs/images/screenshot-albums.png" />
<img width="32%" alt="Arranging the window" src="docs/images/screenshot-arrange.png" />
</p>

## Install

**Snap Store** (recommended: updates itself)

```
sudo snap install musicwell
```

For music on other drives (under `/media` or `/mnt`), allow access once:

```
sudo snap connect musicwell:removable-media
```

**AppImage**: download `Musicwell-x86_64.AppImage` from the
[Releases](https://github.com/bobwellapps/musicwell/releases) page, then:

```
chmod +x Musicwell-x86_64.AppImage
./Musicwell-x86_64.AppImage
```

It needs a 64-bit distro from about 2021 or newer (glibc 2.34+). If it won't start, install
FUSE (`sudo apt install libfuse2`). To add it to your menu, use Gear Lever or AppImageLauncher.

**From source** (Python 3.10+):

```
pip install --user .
musicwell
```

## Features

**Your library**
- A column browser (genre, artist, album and more), artist pages, every album as covers, and a
  sortable song list with the columns you choose.
- Ratings, play counts, playlists, a queue, and a powerful search (`artist=queen year>1990`).
- Albums on more than one CD are kept together as one album.
- Stats: your top artists, albums and songs, listening over time, and radio listening too.

**Arrange it your way**
- Ready-made layouts (Default, Albums, Artists, Vinyl, Minimal and more), or build your own.
- Unlock the window and drag any item, such as the cover, lyrics, buttons, seek bar or lists,
  into the side panels, the panel across the top, the play bar or the top bar, at any size.
  Undo with Ctrl+Z.
- Each layout and tab can remember its own panels and window size.
- 23 colour themes, colours taken from the album cover, and the cover as a soft background.

**Lyrics and more**
- Lyrics that scroll and highlight the line being sung (when synced lyrics are available);
  click a line to jump there.
- Album covers, artist photos and artist information looked up for you.

**Radio and Discover**
- Tens of thousands of internet radio stations, with favourites and what each one is playing now.
- Like a song you hear on the radio, get told when a station plays a song you have, and swap
  artist and title for stations that send them the wrong way round.
- Discover music like the song that's playing, and free music to stream.

**Sound**
- Gapless playback, fades and crossfades, and volume levelling (ReplayGain).
- A 10 or 15 band equalizer with presets.
- Cast to Chromecast and play on Sonos speakers.
- Media keys, desktop media controls, a tray icon and notifications.

## Reporting problems

Please open an [issue](https://github.com/bobwellapps/musicwell/issues). Say what you did,
what happened, and whether you use the snap or the AppImage. **About (F1) → System → Copy**
gives the details that help, and **Open log** shows Musicwell's log to attach.

## Licence

Copyright (C) 2026 bobwellapps

Musicwell is free software, released under the GNU General Public License, version 3 or
(at your option) any later version (GPL-3.0-or-later). See [LICENSE](LICENSE) for the full text.
The parts it's built on, each under its own licence, are listed in
[packaging/licenses](packaging/licenses/THIRD-PARTY-NOTICES.md).

The **Musicwell name and icon** are not covered by the licence and may not be used for other
projects, including modified versions (forks). See [TRADEMARKS.md](TRADEMARKS.md).
