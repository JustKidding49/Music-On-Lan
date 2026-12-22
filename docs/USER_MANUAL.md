# Music On LAN — User manual

Version 0.6.12 · LG TV (tested on webOS 5.x and 2.x)

Music On LAN turns your LG TV into a player for your Music Assistant server:
it plays the music, shows the cover and the lyrics, and controls your Home Assistant lights.

**Contents**: [Installation](#1-installation) · [Configuration](#2-configuration) · [Use](#3-use) · [FAQ](#4-faq)

---

## 1. Installation

Install **Music On LAN** from the **LG Content Store** on your TV, then open it. You need a **Music Assistant** server on the same network as the TV: the application provides no music, it plays the music of your server.

---

## 2. Configuration

### 2.1 Start page

Each time the application opens, five steps are checked:

| Step | Meaning |
| --- | --- |
| Music On LAN | The application is ready |
| Music Assistant server | The server is configured |
| Home Assistant server | **Ready**, **Not connected** or **Not configured** (optional, never blocks) |
| Sendspin | The audio link is established |
| Audio output | The TV is ready to play |

When everything is ready, press **Launch**. The **Language** button, at the top right, changes the language at any time.

### 2.2 Connecting to Music Assistant

The first time, there are two ways:

- **Automatic discovery**: the TV looks for servers on your network. Choose yours, then enter your Music Assistant name and password.
- **Manual configuration**: enter the server address (`192.168.x.x` or `https://…`), the Music Assistant port (`8095`), the Sendspin port (`8927`), the name and the password.

The password is only used to obtain an access token.

Each TV appears in Music Assistant under its own name, in the form `MoL-LG-Player_[TV name]`.

### 2.3 Settings

Open the settings with the button at the top right, next to the time.

| Section | Content |
| --- | --- |
| **Connections** | Music Assistant, Home Assistant |
| **Display** | **Modern** or **Classic** style, screen dimming after inactivity (5, 10, 2 minutes or never), **audio spectrum screensaver** (yes/no) and the delay before it starts (1, 2, 5, 10 or 15 minutes). It appears while music plays, with the time, date, title and artist. **Screensaver style** offers twelve drawings: Mirror, Sun, Sonar, Mountains, Horizontal bars, Vinyl, Spectrogram, Bubbles, Stacked ridges, Pulse, Night city and Karaoke (previous, current and next lyric lines). **Alternate styles** (never by default, or every 1, 3, 5 or 10 minutes) moves to the next style. **Spectrum sync** (−0.3 to +0.3 s) fine-tunes the timing with the sound. Any remote key closes it. To start it by hand, select the **artwork** on the player screen and press OK |
| **Date and weather** | Date and time format, weather icon, temperature, source (Open-Meteo with a city, or Home Assistant) |
| **Light scenes** | Lights of each scene (needs Home Assistant connected) |
| **Accessibility** | Text size, reduced animations, enhanced contrast |
| **Language and region** | Automatic, French, English, Spanish, German, Italian, Portuguese (Brazil) |
| **Help and maintenance** | Cards for the TV, the application and the servers, state of the services, **Refresh states** button (runs the checks again without leaving the settings), logs, diagnostics, reset |

### 2.4 Home Assistant (optional)

1. In Home Assistant, preferably create an account reserved for the TV, **without administrator rights**.
2. In **Settings > Connections > Home Assistant**, enter the address (`http://192.168.x.x:8123` or `https://…`) or start the automatic search.
3. Enter the name and the password, then the two-factor code if it is asked for.

With an `http` address, the password travels unencrypted on your network.

### 2.5 Light scenes

In **Settings > Light scenes**, tick the lights of each of the four scenes:

- **Ambiance**: colors taken from the cover, to the rhythm of the music. Five settings, shown when the Ambiance tab is selected, adapt the effect to your taste (they apply immediately, even while the scene is running):
  - **Sound range**: *Automatic* adapts the intensity of the light to the track, from its quiet parts to its loudest, so the rhythm shows better; *Fixed* keeps a constant scale.
  - **Bass detection**: follows the kick drum and the bass rather than the overall volume. Strong beats raise the light, which falls back between them.
  - **Time between changes** (slider, from 250 ms to 1 s): the shorter it is, the faster the lights react. Use the left and right arrows of the remote. Beyond a few changes per second, some bulbs cannot keep up: if the effect becomes jerky, make the interval longer.
  - **Color changes** (slider, from slow to fast): how quickly the colors of the cover follow one another.
  - **When the music is paused**: keep a soft light, or the last level.
- **Party**, **Cinema**, **Night**: preset lighting.

Before a scene is turned on, the TV remembers the state of each light and restores it when the scene is turned off. The color of a light that was off at the start cannot be restored.

> **Do not choose bulbs that are already driven by Music Assistant's Hue plugin.** Two commands on the same bulbs get in each other's way: the colors jump and the original state is restored badly. Keep the scenes for lights that Music Assistant does not control (or first turn off the Hue synchronization for those bulbs).

### 2.6 Information

**Settings > Help and maintenance** starts with four cards:

- **Your LG TV**: webOS version, model, the TV's IP address and the profile used by the application (modern, legacy or safe, chosen automatically from what the TV can do).
- **Music On LAN**: installed version and the button for this manual (the manual is shown in French when the interface is in French, and in English for any other language).
- **Music Assistant server**: state (Connected, Disconnected or Not configured), address, Music Assistant port, the name used to log in, SendSpin port, the state of SendSpin and of the local audio bridge (active or inactive), the player name as Music Assistant sees it, the number of players detected by Music Assistant and the pairing code of this player (only shown when you press **Show pairing**, and hidden again as soon as you change section).
- **Home Assistant**: state, address and the name used.

The name of a server only appears while the TV is connected to it. For Music Assistant, it is remembered at login: if the card says "Not recorded" while you are connected, log in once more (**Settings > Connections**) so that it shows.

---

## 3. Use

### 3.1 The player screen

On the left: cover, title, progress and controls (favorite, shuffle, previous, play/pause, next, repeat, volume and mute). The volume bar follows the TV's volume.

On the right, the tabs:

| Tab | What you do there |
| --- | --- |
| **Queue** | See the coming tracks; play now, play next, remove, save the queue |
| **Lyrics** | Synchronized lyrics when they are available |
| **Discover** | For you, favorites, tracks, artists, albums, playlists and search (tracks, artists, albums and playlists, in the library and at your music providers; from Favorites, in your favorites only) |
| **Speakers** | Transfer playback or group players |
| **Home Assistant** | Turn a light scene on or off (greyed out if Home Assistant is not connected) |

### 3.2 Transferring and grouping

- **Transfer**: choose a player, then **Confirm transfer**.
- **Create a group**: choose the players, then **Add to group**.
- **Dissolve**: on the **Active group** card, choose **Dissolve group**.

Only players that are compatible with each other, according to Music Assistant, can be grouped.

### 3.3 Remote control

| Key | Action |
| --- | --- |
| Arrows | Move around |
| OK | Select |
| Back | Go back; from the player, go back to the tab and then quit |
| Play, pause, stop | Control playback |
| Rewind / fast forward | Go back or forward 10 seconds |
| Remote volume | Only sets the TV's volume |

---

## 4. FAQ

**The server is not found automatically.**
Use the manual configuration. Discovery does not work with the "Music Assistant" application installed inside Home Assistant.

**"SendSpin is not responding".**
Check the server address and that port `8927` can be reached from the TV.

**The "Launch" button does not appear.**
Look at which step stays pending. Check that Music Assistant is running, then restart the application.

**The Home Assistant tab and "Light scenes" are greyed out.**
Home Assistant is not configured or does not answer. Check **Settings > Connections**.

**The colors of my lights jump during a scene.**
These lights are probably also driven by Music Assistant's Hue plugin. Remove them from the scenes (see section 2.5).

**The lyrics are late or early.**
They follow the position provided by Music Assistant. Check that it is the same version of the track: the lyrics of another edition may be off.

**Some tracks have no lyrics.**
No source offers any for those tracks.

**The transfer to a speaker fails.**
The speaker must be able to reach the address of the audio file provided by Music Assistant. This depends on the configuration of your server.

**How do I erase everything?**
**Settings > Help and maintenance > Reset configuration**. The server address and the accesses are erased; the player identity, the pairing and the language are kept.

**Where do I find the installed version?**
**Settings > Help and maintenance**.
