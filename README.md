# A/B switcher

Compare up to nine versions of an audio track in the browser, e.g. track EQ,
noise cancellation algorithms or microphone quality. All tracks play in sync,
and a keypress switches which one you hear without losing your place. A
spectrum panel shows how they differ. Try it at https://aioue.net/ab-switcher/.

It is one HTML file with no build step and no dependencies. Audio is decoded
in the page and never leaves your computer.

![The example loaded: a song and its fat bass edit, with the average spectrum of each overlaid](docs/screenshot.png)

## Use it

Open `index.html` and drop in audio files: WAV, FLAC, MP3, M4A, or anything
else your browser can decode. **Load example** loads two 10 s clips, a song
and its fat bass edit, to try it without files. The ✕ button on a track
removes it; **All ✕** under the list removes them all. Tested in Chrome and
Brave on macOS.

Your last session comes back on refresh: the tracks, which one is playing,
loop markers, view, loudness match, blind mode and the playhead position (it
does not start playing; browsers need a keypress first). It lives in this
browser's IndexedDB and never leaves your computer. **All ✕** deletes it.
If the browser's storage is full, the status line says so and playback is
unaffected.

| Key | Action |
|-----|--------|
| `1`–`9` | Switch to that track |
| `Tab` | Next track |
| `Space` | Play or pause |
| `←` `→` | Seek 5 s (`Shift` for 30 s) |
| `,` `.` | Seek 0.1 s (`Shift` for 0.5 s) |
| `L` | Loop on or off; with no markers it loops the whole track |
| `[` `]` | Set loop start and end at the playhead and turn looping on; `\` clears the markers |
| `S` | Spectrum view: live, average, difference |
| `M` | Loudness match on or off |
| `B` | Blind mode on or off. Off restores the order and names |
| `R` | Reveal which key plays which track (`R` again or `Esc` closes it) |

Holding `,` or `.` while playing moves a preview and seeks once when you let go,
so the sound doesn't stutter on every repeat.

## What it does

- **Rename and reorder.** Double-click a track's name to rename it (Enter or
  click away saves, `Esc` cancels). Drag a row, or the dots at its left, to
  reorder: the top track is key 1 and what *Difference* compares against, and
  playback carries on. Both are off in blind mode.
- **Loop edges.** Once the loop band shows on the seek bar, drag its left or
  right edge to move that marker. The loop updates when you let go.
- **Waveform.** The seek bar draws the selected track's waveform behind the
  playhead. In blind mode it draws every track overlaid, so it doesn't give
  away which one is playing.
- **Touch buttons.** On a phone or tablet, a row under the controls has
  −0.5 −0.1 +0.1 +0.5 s seeks and loop start, end and clear, for the keys
  you don't have.
- **Sample-locked playback.** Every track starts on the same Web Audio clock.
  Switching is a 5 ms gain crossfade, so there is no gap and no click.
- **Loudness match** (off by default). Measures each track's integrated
  loudness (ITU-R BS.1770, in LUFS) and turns louder tracks down to the
  quietest. Without it, the louder version tends to win.
- **Blind mode.** Shuffles which key plays which track and hides the names
  and the spectrum. `R` opens a panel listing which key plays which track;
  blind stays on and the spectrum stays hidden.
- **Spectrum.** *Live* shows every track at the playhead, not only the one
  you hear. *Average* is the whole-track spectrum. *Difference* is each track
  minus the first, so a flat line means nothing changed in that range. Hover
  for values.
- **Share.** The **Share** button downloads one HTML file
  (`ab-switcher-YYYY-MM-DD.html`) with your tracks and settings inside. It
  opens anywhere, including from a file, with nothing else needed. It holds
  every track's audio file, so it can be large; the status line shows the
  size and warns above 200 MB. Opening a shared page never touches your own
  saved session.
- **Memory warning.** Decoded audio takes about ten times the size of the
  files. Above 500 MB the status line says how much is in memory: close
  other tabs or load fewer tracks.
- **One tab at a time.** Starting playback pauses the page in any other tab,
  so two copies never play over each other.

## Preload tracks

To open the page with tracks already loaded, put each track in a script next
to the page. Browsers block a local page from reading files beside it, but
they allow scripts.

```sh
ffmpeg -i mix.wav -c:a flac mix.flac
mkdir -p tracks
{ printf '(window.PRELOAD = window.PRELOAD || []).push({name: "My mix", b64: "'
  base64 < mix.flac | tr -d '\n'
  printf '"});\n'; } > tracks/1.js
```

Then add this line before `<main>` in `index.html`:

```html
<script>window.PRELOAD_FILES = ["tracks/1.js", "tracks/2.js"];</script>
```

## Licence

The code is MIT. The example clips in `examples/` are not: they are 10 s
excerpts of ESCAPE VELOCITY by [anabology](https://claudia.gallery) and of a
fat bass edit of it by [aioue](https://aioue.net).
