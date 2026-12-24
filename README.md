# Stem Studio

A free stem mixer that runs entirely in the browser. Stems in, finished songs and videos out.

Live version: https://stealtheye.io/studio?utm_source=github&utm_medium=oss&utm_campaign=stem-studio

## What it does

- Load audio stems onto separate lanes and mix them in the page.
- Each stem gets Volume, Bass, Treble, and one Enhance dial. The dial is driven by measurements taken from that stem on import.
- Remove silence cuts flatline and dead stretches out of every stem.
- Save project writes one .stemproj file with every stem kept separate. Open project puts each stem back on its own lane.
- A video lane takes a clip or stills and locks to the same playhead as the audio lanes.
- Export WAV renders the mix exactly as set. Export Video and All platforms render the video with the mix as the audio bed.
- Fit, when switched on, time-stretches and pitch-shifts an imported stem to the session tempo and key.
- Nothing is uploaded. All audio and video processing happens on your machine, in your browser.

## Run it yourself

Serve this folder with any static file server and open index.html.

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000 in a browser. Open it over http or https rather than file://, because the page loads its tempo and pitch engine from a file beside it.

## Files

- `index.html` — the whole tool: markup, styles, and code in one file.
- `assets/soundtouch.js` — the SoundTouch tempo and pitch engine, loaded unmodified at runtime.
- `assets/soundtouch-LICENSE.txt` — the SoundTouch licence.

## Browser notes

Video export uses MediaRecorder and works in Chrome and Edge. The exported video format depends on the browser: mp4 or webm.

## Licence

Stem Studio's own code is MIT licensed. See `LICENSE`.

SoundTouch is a separate component. It is licensed under LGPL-2.1-or-later and is copyright Olli Parviainen, Ryan Berdeen, Jakub Fiala, and Steve 'Cutter' Blades. Its licence text is in `assets/soundtouch-LICENSE.txt`. See `NOTICE`.
