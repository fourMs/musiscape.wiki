For a recording without songs to find --- a long improvisation, a concert in one piece --- the
question is not *what key is it in* but *when does it move, and in what*. Since 0.9.0 musiscape
answers that per second.

## The time-course

`musiscape.timecourse.music_timecourse(y, sr)` returns, at one row per second: chroma of the
harmonic component with its entropy and clarity, keys in 30 s windows (Krumhansl--Kessler), the
harmonic-change function, a tempogram with local tempo and pulse clarity, MFCC / centroid /
flatness / harmonic share, register as energy-weighted MIDI pitch with its spread, and timbre
novelty. `section_summary` folds it per section, `timecourse_figures` draws the chromagram, the
tempogram and the time-course, and the CLI verb `musiscape timecourse <folder>` does it for every
recording in a folder.

Two readings to keep in mind:

- **Pulse clarity first.** The tempogram's argmax is always a number; only where pulse clarity is
  high does it mean a pulse. On the 56-minute improvised concert the module was written for, the
  clarity stayed near 1.2 throughout and the "tempo" of 120 BPM was the tempogram's prior, not the
  music's.
- **Keys that wander are a finding.** That concert's whole-track estimate said *C minor*. Per
  window it said C minor and C major most of the time, D-sharp major in the opening, A and D
  minor in the violin-led middle --- a music of pedal points, which one number had hidden.

## What is in front

`musiscape.foreground.instrument_foreground(y, sr)` gives three per-second proxies for the kind
of sound that leads a mixture --- *pitched* (harmonic energy weighted by pYIN voicing), *low*
(below 180 Hz) and *noise* (percussive residual times flatness) --- and `foreground_labels` turns
them into one label per second where one clearly leads. They are proxies, not stems: a synthesiser
holding a clear note scores as pitched. On the concert, the pitched proxy tracked the violin and
the other two the electronics, checked against photographs and an AudioSet tagger; do the same
check before you name a proxy after an instrument.

## Notes, not onsets

For a piano, `musiscape.transcribe.transcribe_piano(y, sr)` (optional extra
`musiscape[transcribe]`, Kong et al.'s high-resolution model, CPU is fine) returns every note
with its onset, offset, MIDI pitch and velocity, and `notes_per_second` folds them onto the
second clock as density, mean pitch, mean velocity, pitch spread and notes sounding. On a
piano improvisation the signal's onset detector found 32 to 83 events per minute where the
notes number 58 to 300, because chords and runs merge into one attack. Aligning a painter's
strokes to the notes rather than to the detected attacks changed the reading: against the
attacks her strokes coincided with the pianist's playing when he led; against every note they
fell in the gaps between notes in all three takes.

## Where this came from

The module was built for a study of live painting to music (a painter following a violinist and
an electronics performer for an hour, wearing an eye tracker), where the painter's motion and
pupil had to be laid against the music's register, harmony and density second by second. The
same per-second tables are what [MGT-python](https://github.com/fourMs/MGT-python) correlates
with quantity of motion, and what its scrollable pages draw beside motiongrams.
