# OBS Song Searcher for Churches

A lyrics display and music finder for **OBS Studio**. Everything is plain HTML, so there is nothing to install and no build step.

- **`index.html`: Song Searcher and Lyrics Projector.** A song library (Title / Author / Copyright), a stanza picker, themes, and a clean output for live video.
- **`music-finder.html`: Music Finder.** Search free and legal music (Jamendo, Internet Archive, Apple previews) and show a now-playing card.

## Quick start

1. Download or clone this repo to a permanent folder, e.g. `C:\Lyrics\`.
2. In OBS add the control panel as a dock: **View → Docks → Custom Browser Docks**
   - Name: `Lyrics`
   - URL: `file:///C:/Lyrics/index.html`
3. Add the output to your scene: **Sources → + → Browser**
   - URL: `file:///C:/Lyrics/index.html?output`
   - Width `1920`, Height `1080`
4. In the dock's **Style** tab, tick **transparent (OBS)** so only the words show over your video.
5. Open **Songs**, click a song, then click a stanza to put it live. Press **B** to blank the screen.

For the Music Finder, add a second dock pointing at `music-finder.html`. To get its sound onto the stream, also add it as a Browser Source with **Control audio via OBS** ticked.

## Keys

| Key | Action |
| --- | --- |
| `→` / `Space` | Next stanza |
| `←` | Previous stanza |
| `B` | Blank / unblank the screen |

## Songs and lyrics

- Songs are saved in your browser's storage as you type. Use **Backup** and **Restore** in the Songs tab to keep a copy as `lyrics-library.json`.
- Lyrics are **not** fetched automatically. Use the phrase search to find a song, copy the lyrics yourself, then click **Save lyrics from clipboard as a new song**.
- Only display lyrics you own, that are in the public domain, or that you are licensed to show. The included sample, *Amazing Grace*, is public domain.

## Themes

Pick a built-in theme, save your own, or import and export `.json` theme files:

```json
{
  "name": "Sunday Teal",
  "style": {
    "size": 10,
    "font": "Georgia, serif",
    "color": "#ffffff",
    "bg": "#0a2328",
    "transparent": false,
    "align": "center",
    "upper": false,
    "shadow": true,
    "showTitle": false
  }
}
```

## Music Finder notes

- Jamendo needs a free client ID from <https://devportal.jamendo.com>.
- Apple results are 30-second previews. Check each track's license before using it on a monetized stream.

## Colours

Mint blue `#8ff0d8` and teal blue `#14a3a8` on a deep teal background `#0a2328`.

## Hosting on GitHub Pages (optional)

Settings → Pages → deploy from the `main` branch. The tools then work from `https://<user>.github.io/<repo>/`, and you can use that address in OBS instead of a `file:///` path.

## Upgrading from an earlier version (keep your songs, themes and fonts)

This version uses the same storage as every earlier one, so your songs, themes, font and colours carry over **as long as OBS opens it from the same address**.

1. Keep the file name and folder you already use in OBS. If your dock points at `lyrics-projector.html`, rename `index.html` to `lyrics-projector.html` and replace the old file. Do not change the dock settings.
2. Right-click the dock and choose **Reload**.
3. Before upgrading, make a copy for safety: in the old version, **Songs → Backup** saves your songs, and **Style → type a name → Export** saves your font and colours.
4. If you do move to a new address (for example GitHub Pages), open the new version and use **Restore** for the songs file and **Import theme** for the look. The new Backup file includes songs, themes, font and colours in one file.
5. The tool also keeps a daily safety copy and recovers it automatically if your song list is ever found empty.

Fonts: pick one from the list, or type the name of any font installed on the computer into **Your font**.

## Credits

Designed by Reaiah Azel.
