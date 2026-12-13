musiscape assumes one file is one track. A concert breaks that assumption:
one long recording holds a sequence of songs, and it usually arrives as
several files, because the camera split at a size limit partway through the
evening.

Analysed as it arrives, such a recording averages a whole evening into a
single key and a single tempo, and neither describes any song. `segment` finds
the songs first. `musiscape.examples.demo_concert` writes a synthetic concert to try it on:
one WAV file of 365 s with three songs, applause after each, a spoken introduction and room
tone, the recording the figures below are drawn from.

```python
import musiscape as ms

ms.examples.demo_concert("/tmp/concert")      # /tmp/concert/synthetic-concert.wav
```

```bash
musiscape segment /tmp/concert -o /tmp/concert/analysis
musiscape report  /tmp/concert/analysis/songs
```

The folder `segment` writes is an ordinary collection, so the other verbs
accept it.

## Flatness, not level

Silence does not mark the end of a song. An enthusiastic room is as loud as
the band, and a hall between songs is not silent. On the material the method
was developed on, applause peaked within 3 dB of the music.

Spectral flatness separates them. Applause is broadband noise and
measures flat, while played music is tonal and measures roughly an order of
magnitude lower. On a 53-minute concert recorded to a camera's built-in
microphone:

| | level | spectral flatness |
|---|---|---|
| songs | ≈ −20 dB | 0.001 to 0.006 |
| applause, talk, room | −27 to −40 dB | 0.02 to 0.07 |

The two form distinct modes, so the threshold comes from the recording's
own distribution, by Otsu's method on log-flatness (the cut that best
separates a histogram into two groups), and not from a fixed number. The
ratio survives a change of room and microphone, but the absolute values do
not.

![Histogram of per-second log spectral flatness for a synthetic concert, with the songs in a tonal mode on the left, applause, talk and room tone in a flat mode on the right, and the Otsu threshold between them.](https://raw.githubusercontent.com/fourMs/musiscape/main/docs/img/concert_flatness.png)

## Two conditions on the split

Otsu returns a threshold for any distribution, including one with a single
mode. Given a rehearsal tape that is music throughout, it still cuts the
recording in half and invents a boundary. The flatness split is therefore
used only when the two classes are separated, by at least 0.7
decades, and populated, with neither below 5% of frames. Failing either, the
flatness test is dropped and level alone decides.

The population condition is there because separation on its own is not
bimodality. A single stray frame far from an otherwise single spike
separates the class means while the threshold lands inside the spike.

The threshold is the upper edge of the winning histogram bin, not its
centre. A sharp spike puts many frames at one value, and a centre-valued cut
would divide the spike.

## One concert, several files

Files are read in name order. Cameras number sequentially, so that is
playing order. A span running to the end of one file and resuming at the
start of the next is one song, because the camera split at a size limit
and not at a musical boundary.

The cross-file join is applied before the minimum-length test. A song the camera cut 10 s before its end is
then a whole song, where testing first would have discarded both halves as
fragments.

Times are reported on a concert clock that runs from the start of the first
file and treats the files as butted together. A camera that stops and
restarts loses a few seconds at each join, on the reference material 25 s and
13 s, and that loss is not recoverable from the audio. The clock therefore
drifts behind wall time by however long the changeovers took, and the
manifest's `parts` carry the true offsets into the source files.

## The timeline

`segment` labels every second and draws it as one ribbon, so a whole evening
fits on a strip. It uses five labels: `music` taken from the setlist, so the ribbon
and the song listing cannot disagree, then `applause`, `voices`, `quiet` and
`other` decided frame by frame from level, spectral flatness, and how much
that flatness moves.

Speech is the hardest label. A syllable-rate modulation measure separates
nothing on this material: 0.17 for the room against 0.18 for the band.
Speech swings between voiced and unvoiced several times a second, while a
clapping room is stationary noise, so the classifier reads the
*variability* of flatness, not its rate.

`other` is a real answer and not a leftover. It marks frames that are
audible but match nothing cleanly, which is the classifier declining to
guess.

![The timeline that segment draws for a synthetic concert: three songs in blue, applause in orange after each, a spoken introduction in green and quiet gaps in grey, as a waveform coloured by label.](https://raw.githubusercontent.com/fourMs/musiscape/main/docs/img/concert_timeline.png)

## Handing the rest to ambiscape

What happens between the songs is a soundscape question. The non-music spans are written to a folder `ambiscape analyze` reads as one
session:

```bash
musiscape segment  /tmp/concert -o /tmp/concert/analysis
ambiscape analyze  /tmp/concert/analysis/other
```

Neither package imports the other. The files are FLAC, which is lossless,
about half the size of WAV and read natively on both sides. Every name leads
with a `YYYYMMDD_HHMMSS` stamp from the recording's own clock, which is what
recorders write and what ambiscape reads. Without the stamp, a span falls back to its file
modification time and the session has no timeline.

## Reading a concert's key and tempo

The two gates on the [[Methodology and Caveats]] page need care here. Both are computed on whole-song statistics, and a
4-minute live take is the case they were not calibrated on.

`pulse_R` folds a whole song at one global period. A live band drifts, so
the resultant collapses even where the beat is steady, and a concert can
read below the 0.1 threshold song after song.

`chroma_entropy` is computed on a whole-song mean chroma. A full band in a
reverberant room flattens that average far more than the solo instrumental
material the threshold was calibrated on, so a concert sits near the
log2(12) ceiling throughout. That is not by itself evidence of no tonal
centre.

`musiscape.stability` measures both quantities per 20-second window, and
`key_agreement` and `tempo_agreement` ship beside the gated numbers. They
answer whether an estimate holds still across the track. This is a narrower
question than whether the music is tonal or pulsed, and one that can be
answered. The keyscape card shows the same thing visually, since a stable
tonal centre paints one colour across the whole triangle, where an
artefact paints a patchwork.

## There is no pulse gate

No descriptor reports whether a track has a beat, because on live material
no statistic of periodicity can tell one.

Applause is rhythmic. A room clapping in near-unison has a periodic onset
envelope, and measures of beat strength or of tempogram peak prominence put
it in the same range as the songs it sits between. Separating the two is
what `segment` uses spectral flatness for.

For a single track, read the tempogram. `musiscape figures --width 1920`
draws it with a labelled BPM axis, where a bright band holding level across
the width is a steady tempo and one that bends is a band speeding up or
slowing down.

![Tempogram of a synthetic track that speeds up from 100 to 130 BPM, drawn by musiscape figures: the bright band rises across the width, with fainter bands at half and a third of the tempo.](https://raw.githubusercontent.com/fourMs/musiscape/main/docs/img/tempogram.png)

> A boundary is cheap to check and expensive to get wrong. The clips are
> written at 44.1 kHz for that reason. Listen to the first 10 s of
> clip.

## A recording without songs

When there is nothing to split, as in one continuous improvisation, use the per-second time-course in
[[Time-Course and Foreground]]: windowed keys, harmonic change, pulse clarity, register
and timbre novelty, one row per second, with `musiscape timecourse <folder>` on the command line.

## Labelling the evening from AudioSet tags

The flatness classifier above is cheap and was calibrated on one camera-mic concert. It
hears loud rock as applause and noise music as "other", and on a nine-act concert the song
finder found seven pieces. With `ambiscape[ml]` installed (`pip install 'musiscape[tagging]'`),
`musiscape.tagging` labels the evening from PANNs posteriors:

```bash
musiscape segment /tmp/concert -o /tmp/concert/analysis --method panns --device auto
```

```python
from musiscape import concert, tagging
from musiscape.io import load_recording
wav = "/tmp/concert/synthetic-concert.wav"
y, sr = load_recording(wav)
songs = concert.find_songs([wav])
res = tagging.segment_concert(y, sr, songs=songs, device="auto")
res["spans"]      # music / applause / voices / quiet / other, contiguous from 0 to the end
```

The chain takes the maximum over a group of AudioSet labels per class (choir, singing and the common
instruments count as music, because "Music" itself sits low on a capella and on a solo
instrument heard from the room), a weighted decision per frame with a level gate for
silence, a 10 s majority filter, run-length spans, per-class minimum durations,
`absorb_other` (loud sound that is neither speech, applause nor silence, beside music, is
the piece: laptop sets, noise music), snapping to the song finder's boundaries, and
`refine_music_onsets`, which moves the start of a piece back to where the sound begins so a
click on a piece does not land after the first note. The span vocabulary is the same, so the
timeline and the exports work unchanged. On the nine-act concert it found nine of nine.

## Matching the setlist

```bash
echo '[{"nr": "1", "act": "Opening"}, {"nr": "2", "act": "Ballad"}, {"nr": "3", "act": "Finale"}]' > /tmp/running-order.json
musiscape segment /tmp/concert -o /tmp/concert/analysis --setlist /tmp/running-order.json   # writes setlist.json
```

`musiscape.setlist.load_setlist` reads a JSON list of acts or the first table of a `.docx`
running order (Nr. / Innslag / Låt / Medvirkende columns, the IMV *kjøreplan*).
`align_setlist(pieces, acts)` matches the pieces to the acts. Given only the audio the
match is by running order. Given the transcribed introduction before a piece
(`{"id": ..., "intro": text}`, from any speech recogniser), it matches the names the
host says, ignores the ones the host *thanks* (those belong to the act that has finished),
counts a name after "vær så god", "ved" or "I now call upon" extra, places the rest by running
order or continues the previous act, and reports the acts nobody was matched to as `not_detected`.
People match on a surname alone. A title of three or more capitalised words matches only as a
phrase, so its ordinary words do not fire on any speech. A name that two acts share names neither.
An introduction that names three or more acts is the programme being read out, which places the
piece by running order unless one of the names follows a hand-over cue.
On the same concert that recovered a reordered programme with two cancelled acts and one
participatory number that was never a piece. `act_title(act)` gives a display title.


## Memory on long recordings

librosa computes a feature over the whole signal at once. For a two-hour recording the short-time
Fourier transform alone is 2.5 GB of complex numbers, and the harmonic–percussive split holds several
such spectrograms; 56 minutes of audio peaked near 10 GB. `extract_track` therefore analyses a
recording longer than `block_s` (300 s) in blocks through `musiscape.blocked`:

- Each block is cut from the signal exactly where librosa's centred framing puts its frames, and
  padded at the two ends of the recording the way librosa pads them, so the frames are the whole
  signal's own frames. Level, centroid, flatness, zero-crossing rate, the fine level of the TARTYP
  profile and the silence trimming are then the whole-signal values.
- The two global quantities are gathered over all blocks first: the loudest frame, which sets the
  80 dB floor of the decibel spectrograms behind both onset strengths, and the pitch peaks behind
  the tuning estimate.
- The constant-Q chroma and the harmonic–percussive split reach beyond a frame, so their blocks
  carry 5 s of signal on either side, which is discarded.
- `pulse_clarity` scores its grid of candidate periods in chunks; that grid grows with the span,
  and scored in one matrix it needed 11 GB on a 151-minute lecture. With all of this, that lecture peaked at 3.36 GB.

On a 56-minute recording every descriptor equalled the whole-signal extraction except the chroma,
which differed by 1e-4, and the peak fell from 6.35 GB to 3.15 GB. `io.load` reads a track longer
than 20 minutes with ffmpeg straight to mono at the target rate, since librosa decodes the whole
file at its own rate and channel count first; shorter tracks stay with librosa, so a collection
extracted earlier keeps its values.

What still grows with length is the decoded audio, about 5 MB a minute at 22050 Hz, and the
per-frame arrays, which are small beside it.

## The whole pipeline: avsegmenter

[avsegmenter](https://github.com/fourMs/avsegmenter) runs the segmentation and the setlist alignment described
above together with MGT's video analysis (people on stage, camera cuts, videograms) and ambiscape's tagging,
adds speaker turns, and writes a web player with an advanced research view plus archival metadata (EBUCore,
IIIF, PREMIS, JAMS, METS, BagIt). For a concert or lecture video, start there.
