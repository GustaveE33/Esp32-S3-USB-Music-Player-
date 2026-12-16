# Esp32-S3-USB-Music-Player-

An SD-card music player built around an ESP32-S3, a TFT display, five hardware
buttons, and a USB audio device such as a compatible DAC or headset. The
firmware includes a small app-style interface, artwork, playlists, settings,
USB storage mode, and a browser-based SD-card manager.

The project also includes an optional Windows playlist manager for editing the
card while it is mounted on a PC.

## Features at a glance

- Plays MP3, Ogg Opus, PCM WAV, FLAC, and ADTS AAC files from a microSD card.
- Sends audio to a compatible USB Audio Class output at 2-channel, 16-bit,
  48 kHz.
- Provides Loop All, Shuffle, and Repeat One playback modes.
- Shows JPEG album art from supported embedded tags or nearby cover files.
- Organizes the library by artist and by editable M3U playlists.
- Offers eight player-screen themes, color palettes, and visualizer styles.
- Includes a Wi-Fi web manager for importing songs and managing playlists and
  files from a phone, tablet, or computer.
- Can expose the SD card over USB mass storage for direct access from a host.
- Includes configurable screen timeout, music scan folder, playlist folder,
  and SD-card reinitialization settings.
- Includes a small Star Catch game.

## Audio playback

### Supported files

The firmware recognizes files by their extension:

| Audio format | Extensions | Notes |
| --- | --- | --- |
| MP3 | `.mp3` | MP3 decoder |
| Ogg Opus | `.opus` | Ogg container with Opus audio |
| PCM WAV | `.wav`, `.wave` | The web importer accepts 8-bit and 16-bit PCM WAV |
| FLAC | `.flac` | FLAC decoder |
| ADTS AAC | `.aac` | ADTS AAC; `.m4a` is not currently listed as supported |

Recognizing an extension does not guarantee every possible encoding or
parameter combination will decode. Playback depends on the decoder library and
the file's actual contents. The Windows playlist manager currently supports
only MP3 and Opus; the firmware and Wi-Fi manager support the formats in the
table.

### Output and buffering

Audio is decoded into a PCM ring buffer by a background task. The USB audio
host callback consumes those samples and supplies the connected audio device.
Input rates and channel layouts are adapted to the player's 48 kHz stereo
output; mono output requests are mixed down when necessary. Playback volume is
adjustable from the buttons.

MP3 playback uses SD read-ahead buffering. When the next track is known, the
player also preloads part of it to make track transitions smoother. The
playback modes determine which track follows:

- **Loop All** — play tracks in library order and wrap at the end.
- **Shuffle** — play a shuffled order and reshuffle when the current order is
  exhausted.
- **Repeat One** — replay the current track.

The player indexes up to 250 audio files. It scans the configured music folder
and its subfolders up to four levels deep.

### Titles, artists, and cover art

Track titles are currently taken from the filename without its extension.
Artist grouping uses MP3 ID3 artist tags or Opus artist comments when
available. If no artist tag is found, the player tries the filename pattern
`Artist - Title`; otherwise it uses **Unknown Artist**.

The Artists app groups tracks by that artist value. Selecting an artist opens
its track list; selecting a track starts playback.

The TFT player displays JPEG artwork when available:

- Embedded JPEG artwork in supported MP3 and Opus metadata.
- A nearby JPEG file, checked in this order:
  1. `<track-name>.jpg`
  2. `<track-name>.jpeg`
  3. `cover.jpg`
  4. `cover.jpeg`
  5. `folder.jpg`

External cover images must be JPEG files and are limited to 1 MiB. Baseline
JPEG is the safest choice for compatibility. PNG images are not used by the
firmware cover renderer. Themes without an art area skip cover rendering.

## Player interface

### Home apps

The home screen provides:

1. **Music Player** — the full track list and playback screen.
2. **Artists** — browse artist groups and their tracks.
3. **Playlists** — browse, create, and play playlists.
4. **Star Catch** — a simple grid game; move the player marker to collect stars.
5. **Themes** — select the display style and customize its colors.
6. **Settings** — configure screen timeout and SD-card folders or reinitialize
   the card.

### Button controls

Buttons are active-low and are intended to connect between their GPIO and
ground. A long press is approximately 650 ms.

| Screen | Button | Action |
| --- | --- | --- |
| Home | Up / Left | Move to the previous app |
| Home | Down / Right | Move to the next app |
| Home | Select | Open the highlighted app |
| Music | Up / Down | Select the previous / next visible track |
| Music | Left / Right | Skip to the previous / next track |
| Music | Select | Play the selected track, or pause/resume the current track |
| Music | Hold Up / Down | Increase / decrease volume |
| Music | Hold Left | Return to Home |
| Music | Hold Right | Open the manager chooser |
| Music | Hold Select | Open song actions |
| Song actions | Up / Down | Choose an action |
| Song actions | Left / Right / Select on play mode | Cycle playback mode |
| Library | Up / Down, Select | Navigate and open artists, playlists, or tracks |
| Themes | Up / Down, Select | Choose and apply a theme |

The song action menu lets you change playback mode or add a track to a
playlist. In the regular player, hold **Select**, use **Up/Down** to highlight
**Add to playlist**, then choose an existing playlist or create one. When
playing from a playlist, hold **Select** to remove the selected track from
that playlist.

The Playlists app opens a selected playlist directly in the player. Playback
and track skipping remain limited to that playlist. On the playlist list,
tracks can also be added or removed without leaving the device.

### Themes and visualizers

There are eight screen layouts: Classic, Green, Terminal, Modern, Classic
Right, Circular, No Cover Art, and Circular No Art. Each layout can use one of
ten built-in color palettes. The color picker can also save up to eight custom
one-color or two-color palettes. Themes that include a visualizer can switch
between line and block styles.

### Settings

Settings are saved across restarts in ESP32 nonvolatile preferences:

- **Screen off:** Never, 30 seconds, 1 minute, 3 minutes, or 5 minutes.
- **Music folder:** Select the SD-card folder scanned for tracks. Default: `/`.
- **Playlist folder:** Select where playlist files are stored. Default:
  `/.playlists`.
- **Reinitialize SD:** Retry mounting the SD card without manually power-cycling
  the player.

The screen timeout starts after startup work completes and is suspended while
the Wi-Fi or USB manager is active.

## Playlist format and storage

Playlists are plain-text M3U files. Each non-empty line is an SD-root-relative
audio path, for example:

```text
/Albums/Example Artist/Example Track.mp3
```

The default playlist directory is `/.playlists`. The folder can be changed in
Settings; the web and device playlist interfaces use that configured location.
The firmware supports up to 250 entries in a playlist. Playlist storage is
reserved from ordinary file operations to help protect playlist data.

Selecting a playlist starts playback directly in the player interface. Its
queue is limited to that playlist, so next/previous and playback modes operate
within the playlist rather than the whole library.

## Wi-Fi web manager

While on the Music screen, hold **Right** to open the manager chooser, select
**Wi-Fi Manager**, and connect a phone or computer to the hotspot. The device
screen displays the hotspot credentials and address; the manager page is
normally at `http://192.168.4.1/`. The hotspot is local and is intended for
card management, not internet access.

The web manager has four sections:

- **Import:** Upload batches of up to 32 files, choose a destination folder,
  and optionally add imported tracks to a playlist. It checks filenames,
  supported extensions, duplicate names, available space, and playlist
  capacity before transfer. Uploads run one at a time and show transfer
  progress, estimated time remaining, per-file status, and a cancel-queue
  control.
- **Songs:** Browse the music library, select songs in bulk, add them to a
  playlist, or delete files from the SD card.
- **Playlists:** Create or delete playlists; expand or collapse each playlist
  to view its songs; add songs to or remove songs from an individual playlist.
- **Files:** Browse folders, view used and free space, create folders, import
  into the current folder, and copy, move, rename, or delete files and folders.

The web manager serializes file and playlist changes so overlapping operations
cannot modify the card at the same time. Stop the manager on the device or in
the web page when finished; the firmware stops the access point and returns to
the player.

**Before publishing this project, replace the Wi-Fi access-point credentials
compiled into `SongImportService.cpp`.** The device displays the configured
credentials while the manager is running; credentials committed to a public
repository should be considered public.

## USB modes

The manager chooser also offers **USB Storage**. In this mode, the player
exposes the SD card as USB mass storage so a connected PC or compatible phone
can manage files directly.

1. Finish file transfers on the host.
2. Use the host's **Eject** or **Safely Remove Hardware** action.
3. Press **Select** on the player to close USB storage and return to the
   player.

The firmware flushes pending SD writes before leaving USB mode. If a write
error occurs, it blocks exit rather than pretending the card is safe. Returning
from USB storage restarts the player firmware so the SD card is initialized and
scanned again.

Do not let the player and a host computer access the SD card simultaneously.
USB mass-storage support requires the ESP32-S3 Arduino build to use
**USB-OTG (TinyUSB)** mode. Android host support and mount timing can vary by
phone and cable.

The ESP32-S3 can also act as a USB audio host for a compatible 2-channel,
16-bit, 48 kHz USB audio device. This is separate from USB storage mode.

## Windows playlist manager

`windows_usb_playlist_manager/` contains a separate Windows GUI for managing
playlists while the SD card is mounted as a drive. It can:

- Detect candidate removable drives or browse to the SD-card root.
- Find and filter MP3 and Opus tracks.
- Preview artwork and track metadata.
- Create and delete playlists; add or remove multiple tracks; reorder entries.
- Import MP3/Opus files from the PC, optionally into a chosen folder and
  playlist.
- Switch between light and dark themes; remember the theme between launches.
- Write the same M3U format used by the firmware.

It does not rename or delete audio files during an import. For setup, usage, and
build instructions, see
[windows_usb_playlist_manager/README.md](windows_usb_playlist_manager/README.md).

Always eject the card safely in Windows before pressing **Select** on the
player.

## Hardware and firmware setup

The firmware sketch is made up of `player.ino`, `MusicPlayerApp.cpp/.h`, and
`SongImportService.cpp/.h`. Open the sketch in Arduino IDE with the ESP32-S3
board selected. Configure the installed `TFT_eSPI` library's
`User_Setup.h` for the actual display driver, dimensions, and wiring.

The current firmware pin assignments are:

| Signal | ESP32-S3 GPIO |
| --- | ---: |
| SD chip select | 7 |
| SD MOSI | 15 |
| SD MISO | 16 |
| SD SCK | 17 |
| Up button | 1 |
| Down button | 4 |
| Right button | 5 |
| Left button | 2 |
| Select button | 6 |

The SD card uses SPI at 25 MHz, with a 16 MHz retry if initialization fails.
Buttons use `INPUT_PULLUP`; wire each button between its GPIO and ground.
Change the pin constants in `MusicPlayerApp.cpp` if the board wiring differs.

The source uses the ESP32 Arduino core, `TFT_eSPI`, `TJpg_Decoder`, the audio
decoder/source classes included by the firmware, `EspUsbHost`, and the ESP32
USB/TinyUSB support for mass storage. Install the matching libraries and board
core in Arduino IDE before compiling. The Windows tool is independent of the
firmware build.

## Limits and notes

- The firmware indexes up to 250 tracks and scans up to four folder levels.
- The web manager can list songs in folders deeper than the firmware's playback
  scan; keep playable tracks within the four-level scan limit.
- The device and web manager enumerate up to 64 playlist files.
- File extensions are used to choose decoders; there is no universal
  auto-detection for arbitrary containers.
- The Windows GUI's current library and import support is MP3 and Opus only;
  use the device's Wi-Fi manager for WAV, FLAC, or AAC uploads.
- Cover images rendered by the firmware must be JPEG; PNG covers are not
  supported there.
- An on-device file-manager screen is present in the firmware source, but the
  current Home menu does not provide a launcher for it. Use the Wi-Fi manager's
  **Files** section or the Windows tool for accessible file management.
- Always keep a backup of important SD-card contents before performing file
  operations or changing card contents from a host computer.
  
