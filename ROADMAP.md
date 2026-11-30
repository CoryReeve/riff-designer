# Roadmap

Each phase ships as a working version of the same page. Phases 1–5 are done; what each one added is listed below as a history.

## Phase 1: Fretboard reference (done)
Instrument and tuning, click frets, note names, MIDI numbers, chord name, keyboard, sound.

### Phase 1 follow-ups
- [x] **Middle C marked on the keyboard** (MIDI 60).
- [x] **Chord shapes.** Pick a chord (open chords, movable E-shape and A-shape barres, power chords) and have it placed on the neck as a starting point, then click to modify it. Save your own variants (e.g. a G with the B string at fret 3 added) under your own names. Shapes keep their frets in E♭ tuning (names update) and adjust the low string in drop tunings.
- [x] **Piano to neck.** Click a key to see every place on the neck that plays that pitch, then click one to select it. The first step toward going from notation to guitar.

## Phase 2: Riff sequencer (done)
Tab-style grid (strings × time steps), tempo, time signature, note lengths, accents, looped playback.

Lives in the same page as a second view (Fretboard / Sequencer tabs), sharing the neck, tuning, chord shapes and sound, so nothing is built twice.

Done: Fretboard / Sequencer tabs; guitar and bass lanes; 16th-note grid, 1–8 bars, 3–7 beats per bar, tempo; step entry from the neck, power modes and chord shapes, or type frets into the grid; note lengths, palm mute and accent per note; loop, click track, lane mute; riff code to copy and load.

Added later: Copy bar, Paste bar and Duplicate bar (all parts or one), with Undo.

Shelved: triplet/swing grid (not needed for now).

- **Palm muting** belongs here, as a per-note articulation. In the browser it's previewed with a shorter decay and a darker tone. MIDI has no standard palm-mute message, so on export it becomes whatever the chosen guitar plugin expects (usually a keyswitch note or a velocity range), set per plugin.

## Phase 3: Export (done)
- `.mid` file per part (guitar and bass as separate named tracks, tempo included).
- Live MIDI out to a DAW through Web MIDI (Chrome, Edge), with a channel per part and an "all notes off" button.
- Palm mute exported as softer notes or as keyswitch notes (numbers set to match your plugin).
- Riffs saved and opened as `.riff.json` files.

## Phase 4: Render for Suno (done)
- "Bass follows guitar": a root-note bass line generated from the riff, then editable.
- A drum lane (kick, snare, hi-hat, open hat, crash) with presets: rock, half-time, four on the floor, driving 8ths, industrial stomp. Exported to MIDI on channel 10 with General MIDI drum notes.
- WAV export (repeat the riff 1–8 times) to upload as an audio seed.

- Better tones: double-tracked drive guitar (left/right), saturated bass with a sub layer, drum room reverb, and a gentle mix compressor.
- "Add a fill to the last bar" in the drum pattern menu.

## Phase 5: Song structure (done)
- **Riff library**: every Sequencer riff is saved by name (New, Duplicate, Delete).
- **Arrangement tab**: sections (Intro, Verse, Chorus… or your own names), each playing a riff ×1–8; reorder, play the whole song with the current section highlighted, loop.
- Song-wide tempo and tuning.
- Song export: MIDI (all parts, time-signature changes included) and a WAV of the whole song.
- **Summary for Suno**: tempo, estimated key, tuning, instruments, and a section map with the feel of each riff (palm-muted power chords in 16ths, half-time drums, and so on).
- Project files hold the whole library and arrangement.
- Sequencer **Clear** menu (guitar, bass, drums, guitar + bass, everything) with Undo.

## Phase 6: Play it in (optional, on hold until the current version has been used for a while)
Record from a mic or audio interface and convert to notes in the browser (e.g. Spotify's Basic Pitch model), then clean up in the grid.

## Later or separate: sheet music to guitar
Enter or import notation (e.g. MusicXML) and get playable positions on the neck, with a sensible fingering chosen automatically. Big enough that it may become its own tool sharing this one's fretboard code.
