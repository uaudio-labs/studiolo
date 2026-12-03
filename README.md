# StudioLo

A LUNA Add On that gives the open session a mixer styled after a late-80s cassette
portastudio: a cassette deck with turning reels and an LCD tape counter over a mixer with tape
scribble strips, colour-coded knobs and LED meters.

Requires LUNA 3.1.1 or later. The EQ and the Reverb and Delay buses use LUNA's built-in LUNA
Channel plug-in.

Along the top are the cassette (click it to open or create a session), tempo, tape counter and
transport. Each track gets a channel strip with its input, a four-band EQ and Reverb and Delay
sends, and the selected track's fader, meter and timeline are along the bottom.

![StudioLo with a five-track session](screenshot.png)

## Install

1. Download `studiolo.lunaaddon` from the latest release on this repository's **Releases**
   page.
2. Double-click the file. LUNA installs it into its Add Ons folder.

To update, install the newer `.lunaaddon` the same way.

## Use

Open it from **Add Ons > Apps > StudioLo**.

### Deck

- **Add > Track** adds an audio track (name it and choose Mono or Stereo), set up with LUNA
  Channel's four-band EQ and sends to Reverb and Delay buses, which it creates if
  the session has none.
- **Add > Instrument** opens a browser of instrument track presets and instrument presets,
  with search and tags. Pick one to make an instrument track, set up with the same EQ and Reverb and Delay sends as
  **Add > Track**; pick others to try them on that track; **Done** (or double-click a preset)
  closes it.
- Click the cassette for the session selector: open a recent session, or create one. LUNA
  keeps one session open at a time, so this closes the current one.
- **Tempo** shows the BPM at the playhead. **+** and **−** change it by 1 BPM (0.1 with
  Shift); double-click to type a value.
- **QWERTY MIDI** is always on: the computer keyboard plays the selected instrument track (or the
  last one played, if another kind of track is selected). A to ; are the
  white keys, W E T Y U O P the black ones, Z and X change the octave, C and V the velocity.
  **Octave** and **Velocity**, under the QWERTY MIDI label, show and change its settings.
- **Click** turns the metronome on and off. **RTZ** returns to zero. **Rec**, **Play/Pause**,
  **Stop** and **Loop** work as LUNA's own transport does, and follow it.

With no session open, only the cassette shows.

### Mixer

A strip for every visible track, then the buses, with the master last.

- Double-click a name to edit it (Enter saves, Escape cancels). Right-click a track's name for
  **Delete track**.
- **Fader:** drag to set the level; double-click resets to 0 dB. The dB scale matches LUNA's faders.
- **Pan:** drag up or right to turn; double-click centres; arrow keys nudge.
- **Meter** with a held peak and a clip light (click the light to clear it).
- **Mute** and **Solo**; audio and instrument tracks also have **REC** (record arm) and **MON**
  (input monitor).
- **Input** on audio tracks picks the track's input.
- **Instrument** on instrument tracks shows the instrument's preset; click it to pick another.
- **EQ:** four knobs (12 kHz, 2.5 kHz, 400 Hz, 60 Hz) for LUNA Channel's EQ in the channel's
  console slot. Without it they sit dimmed; click one to put LUNA Channel there (it replaces
  another console plugin).
- **Reverb** and **Delay** knobs set sends to the session's Reverb and Delay buses. Click a
  dimmed one to create the bus (if needed) and route the send.
- The **Reverb** and **Delay** buses have a **Settings** button under their name: it opens a
  panel to switch the effect on or off, pick its type (Plate, Hall, Cathedral, Digital, Spring;
  or Digital, Space Tape, Ping Pong) and turn its knobs (reverb mix, size, decay, pre-delay,
  damping, low and high cut, width, level; delay sync, time, feedback, mix). Click a value
  under a knob to type one ("3.5", "800 ms", "1k", "1/8T"); Enter sets it, Escape cancels.
- Click a strip to make it LUNA's focused and selected channel. The focused strip is lit, and
  follows focus changes made in LUNA.
- **Drop audio files** (WAV, AIFF, FLAC, MP3, M4A, CAF) on the mixer: each becomes a new track
  named after the file, mono or stereo as the file is, with the audio from the start of the
  session, set up with the EQ and Reverb and Delay sends like **Add > Track**.

Every drag is one undo step in LUNA. Cmd+Z and Cmd+Shift+Z (Ctrl+Z and Ctrl+Shift+Z on
Windows) undo and redo while StudioLo has the keyboard.

### Timeline

Along the bottom, the whole session for one track: a bar ruler, the track's clips (audio clips
with their waveforms, MIDI clips with their notes), and the playhead. It shows the selected
audio or instrument track. While it records, the take shows in red as it grows: the waveform of
the audio coming in, or the notes as you play them.

- Click to move the play start, loop and edit selection there; drag to select a range.
- Cmd+A selects everything on the track shown. Cmd+X, Cmd+C and Cmd+V cut, copy and paste the
  selected range of the track, Delete clears it and Cmd+D duplicates it (Ctrl on Windows).
  Click where you want a paste to go.
- Zoom with a trackpad pinch, Cmd and the scroll wheel, or Cmd+] (in) and Cmd+[ (out), as in
  LUNA; scroll a zoomed view with the scroll wheel.
- **Drop audio files** on the timeline to put them on its track where you drop them; a line
  shows where while you drag. Several files go one after another.
- Drag the grip on its top edge to resize it; double-click the grip to reset.
