# Riff Designer

A single-page browser tool for getting guitar and bass ideas into a DAW (Reaper, GarageBand) and into AI music tools like Suno.

It runs entirely in the browser: no install, no server, no account.

**Use it now: https://coryreeve.github.io/riff-designer/**

Or download the repo and open `index.html`.

## What it does today (Phase 1: Fret to MIDI)

- **Guitar or bass**, with tuning presets: Standard, Half-step down (E♭), Drop D and Drop D♭ for guitar; Standard and Half-step down for bass. Nudge any string up or down for a custom tuning.
- **Click frets** to build a note or chord, one note per string like a real hand.
- **Power chord modes**: root-5 or root-5-8, stamped from the string you click. Works in drop tunings.
- **Readout**: chord name (with alternates and slash bass), each note with octave, MIDI number, interval and frequency, listed highest first the way they stack in a piano roll.
- **Keyboard** with the selected keys lit, C markers with MIDI numbers, and Middle C (MIDI 60) marked.
- **Octave numbering switch**: C4 = 60 (scientific, Reaper's default) or C3 = 60 (GarageBand, Logic). MIDI numbers are the same either way.
- **Sound**: a plucked-string synth, clean or with drive. Strum with Space, clear with Esc.
- **Chord shapes** (guitar): pick a root and type to get open and barre (E-shape, A-shape) voicings placed on the neck, then click frets to change them. Save your own versions under **My shapes**. Shapes can be named by how they're fingered (a G shape in E♭ tuning sounds G♭) or moved to concert pitch, and the low string is adjusted in drop tunings.
- **Piano to neck**: click a key to see every place on the neck that plays that pitch, then click one to use it.
- **Copy notes** as plain text.
- **Sequencer tab**: a tab-style riff grid with guitar and bass lanes. Place notes from the neck (single notes, power chords or chord shapes) at a cursor that steps forward, or type frets into the grid. Note lengths, palm mute and accent per note; tempo, beats per bar, 1–8 bars, loop, click track and lane mute. Copy a riff as code to keep it, and paste it back to load it.
- **Export**: download a MIDI file (guitar + bass as separate named tracks, or either part alone) with tempo and time signature, ready for Reaper or GarageBand. Palm mute goes out as softer notes or as keyswitch notes for your guitar plugin. Live MIDI out sends notes straight to your DAW from Chrome or Edge. Riffs can be saved and opened as files.
- **Riff library and Arrangement tab**: name and keep as many riffs as you like, then build a song from them in sections (Verse ×2, Chorus ×4…). Play the whole song, export it as MIDI or WAV, and copy a summary (tempo, estimated key, tuning, instruments, section-by-section feel) to paste into Suno.
- **For Suno**: a drum lane with beat presets, a "From guitar" button that writes a bass line under your riff, and a WAV bounce of the whole thing (repeated as many times as you like) to upload as audio in Suno.
- Settings and the last selection are remembered in your browser.

## Using it

Download or clone the repo and open `index.html` in a current browser (Chrome, Firefox, Edge, Safari). Click a fret. That's it.

## Roadmap

See [ROADMAP.md](ROADMAP.md). The short version: a riff sequencer, MIDI export, audio rendering for Suno, song structure, and eventually playing ideas in from a guitar or mic.

## License

MIT. See [LICENSE](LICENSE).

## Status

Early and actively changing. Built by Cory Reeve with Claude.
