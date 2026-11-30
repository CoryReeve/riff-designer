# Riff Designer

A browser tool for sketching guitar and bass riffs, building them into songs, and getting them out as MIDI for a DAW (Reaper, GarageBand) or as audio for AI music tools like Suno.

It runs entirely in the browser: no install, no server, no account.

**Use it now: https://coryreeve.github.io/riff-designer/**

Or download the repo and open `index.html` in Chrome, Edge, Firefox or Safari.

## How it fits together

1. **Fretboard:** find notes and chords on the neck and see where they sit on a piano roll.
2. **Sequencer:** write riffs on a tab-style grid with guitar, bass and drum lanes. Every riff is kept in your riff library.
3. **Arrangement:** put riffs in order as song sections, play the song, and export it.

The neck, tunings, tone and song tempo are shared across all three.

## Fretboard

- **Guitar or bass**, with tuning presets: Standard, Half-step down (E♭), Drop D and Drop D♭ for guitar; Standard and Half-step down for bass. Nudge any string up or down for a custom tuning.
- **Click frets** to build a note or chord, one note per string like a real hand. **Power chord modes** stamp root-5 or root-5-8 from the string you click, and work in drop tunings.
- **Readout:** chord name (with alternates and slash bass), plus each note's octave, MIDI number, interval and frequency, listed highest first the way they stack in a piano roll.
- **Keyboard** with the selected keys lit, C markers with MIDI numbers, and Middle C marked. **Click a key** to see every place on the neck that plays that pitch, then click one to use it.
- **Chord shapes** (guitar): open chords and movable E-shape and A-shape barres by root and type, placed on the neck as a starting point to edit. Save your own versions under **My shapes**. Shapes are named by how they're fingered (a G shape in E♭ tuning sounds G♭) or at concert pitch, and the low string is adjusted in drop tunings.
- **Octave numbering:** C4 = 60 (Reaper's default) or C3 = 60 (GarageBand, Logic). MIDI numbers are the same either way.
- **Sound:** plucked-string synth, clean or driven. Space strums, Esc clears. Copy the notes as text.

## Sequencer

- **Lanes:** guitar, bass and drums (kick, snare, hi-hat, open hat, crash) on a 16th-note grid; 3–7 beats per bar, 1–8 bars.
- **Entering notes:** tap a cell to place the cursor, then click frets, a power chord or a chord shape; the cursor moves on by the note length. Or type fret numbers straight into the grid (arrow keys to move, Delete to remove).
- **Per note:** length (1/16 to whole), palm mute and accent.
- **Drums:** pattern presets (rock, half-time, four on the floor, driving 8ths, industrial stomp), a last-bar fill, crash on bar 1, or click cells to place hits.
- **From guitar:** writes a bass line an octave under the guitar's lowest notes, as a starting point to edit.
- **Editing:** copy, paste and duplicate bars (all parts or one; Ctrl+C/V/D), a Clear menu for any lane, and Undo.
- **Riff library:** New, Duplicate, Delete and name each riff.
- **Playback:** song tempo, loop, click track, mute per lane.
- **Export:** a MIDI file (all parts as separate named tracks, or one part) and a WAV of the riff repeated 1–8 times. Live MIDI out to your DAW from Chrome or Edge.

## Arrangement

- **Sections:** Intro, Verse, Chorus or your own names, each playing a riff from your library ×1–8. Reorder, remove, or jump to a riff to edit it.
- **Play the whole song**, with the current section highlighted; loop it if you like.
- **Export the song** as a MIDI file (all parts, including time-signature changes) or a WAV.
- **Summary for Suno:** tempo, estimated key, tuning, instruments, and each section's feel worked out from your notes (for example "palm-muted power-chord guitar riff in driving 16ths; bass locked to the guitar; four-on-the-floor drums"). Copy it into your Suno style prompt.

## Getting it into your DAW and Suno

- **MIDI files** carry tempo and time signature, with one named track per part: guitar on channel 1, bass on channel 2 (both changeable), drums on channel 10 with General MIDI drum notes, so drum plugins map them without setup. In Reaper, choose to split the file into separate tracks if it asks.
- **Palm mute** goes out as softer notes, or as keyswitch notes set to match your guitar plugin. Accents go out as louder notes.
- **Live MIDI out** needs Chrome or Edge on a desktop (iPhone browsers have no MIDI). On Linux, Reaper listens on a virtual port: `sudo modprobe snd-virmidi`, pick the VirMIDI port in the tool, and enable it in Reaper's MIDI device settings.
- **WAV** files are 44.1 kHz stereo: double-tracked guitar when the tone is set to Drive, bass with a sub layer, drums with a little room, lightly compressed. Upload them to Suno as audio and Extend or Cover from there.

## Saving your work

Everything is kept in your browser automatically. Under **Save or load** in the Sequencer:
- **Download project file:** all your riffs, the arrangement, tempo and tunings in one `.json` file. Use it to back up or move to another device; **Open file** brings it back.
- **Riff code:** copy the riff on screen as text to share it, and paste it back to load it.

## Roadmap

Riff Designer was built in phases: fretboard reference, sequencer, export, render for Suno, and song structure, all done. Still possible: playing ideas in from a guitar or mic (on hold), and a triplet/swing grid (shelved). Details in [ROADMAP.md](ROADMAP.md).

## License

MIT. See [LICENSE](LICENSE).

## Status

Working and in active use; feedback welcome through GitHub issues. Built by Cory Reeve with Claude.
