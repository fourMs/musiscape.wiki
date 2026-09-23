musiscape assumes one file is one track. A concert breaks that assumption:
one long recording holds a sequence of songs, and it usually arrives as
several files, because the camera split at a size limit partway through the
evening.

Analysed as it arrives, such a recording averages a whole evening into a
single key and a single tempo, which is to say into nothing. `segment` finds
the songs first.

```bash
musiscape segment ~/video/concert -o ~/video/concert/analysis
musiscape report  ~/video/concert/analysis/songs
```

The folder `segment` writes is an ordinary collection, so every other verb
accepts it.

## Flatness, not level

The obvious cue for "the song has ended" is that it got quiet. It is the
wrong cue. An enthusiastic room is as loud as the band, and a hall between
songs is not silent; on the material this was developed on, applause peaked
within 3 dB of the music.

Spectral flatness separates them cleanly. Applause is broadband noise and
measures flat, while played music is tonal and measures roughly an order of
magnitude lower. On a 53-minute concert recorded to a camera's built-in
microphone:

| | level | spectral flatness |
|---|---|---|
| songs | ≈ −20 dB | 0.001 to 0.006 |
| applause, talk, room | −27 to −40 dB | 0.02 to 0.07 |

The two form distinct modes, so the threshold is taken from each recording's
own distribution by Otsu's method on log-flatness rather than from a fixed
number. The ratio survives a change of room and microphone; the absolute
values do not.

## Two conditions on the split

Otsu returns a threshold for any distribution, including one with a single
mode. Hand it a rehearsal tape that is music throughout and it will still
cut the recording in half, inventing a boundary. The flatness split is
therefore used only when the two classes are both separated, by at least 0.7
decades, and populated, with neither below 5% of frames. Failing either, the
flatness test is dropped and level alone decides.

Separation on its own is not bimodality, which is why the population
condition is there. A single stray frame far from an otherwise single spike
separates the class means while the threshold lands inside the spike.

The threshold is the winning histogram bin's upper edge rather than its
centre. A sharp spike puts many frames at one value, and a centre-valued cut
would divide the spike.

## One concert, several files

Files are read in name order. Cameras number sequentially, so that is
playing order. A span running to the end of one file and resuming at the
start of the next is one song, because the camera split at a size limit
rather than at a musical boundary.

The order of operations matters: the cross-file join is applied before the
minimum-length test. A song the camera cut ten seconds before its end is
then a whole song, where testing first would have discarded both halves as
fragments.

Times are reported on a concert clock that runs from the start of the first
file and treats the files as butted together. A camera that stops and
restarts loses a few seconds at each join, on the reference material 25 s and
13 s, and that loss is not recoverable from the audio. The clock therefore
drifts behind wall time by however long the changeovers took, and the
manifest's `parts` carry the true offsets into each source file.

## The timeline

`segment` labels every second and draws it as one ribbon, so a whole evening
fits on a strip. Five labels: `music` taken from the setlist, so the ribbon
and the song listing cannot disagree, then `applause`, `voices`, `quiet` and
`other` decided frame by frame from level, spectral flatness, and how much
that flatness moves.

Speech is the hard one. A syllable-rate modulation measure is the obvious
detector and separates nothing on this material: 0.17 for the room against
0.18 for the band. What does separate them is that speech swings between
voiced and unvoiced several times a second while a clapping room is
stationary noise, so the classifier reads the *variability* of flatness
rather than its rate.

`other` is a real answer rather than a leftover. It marks frames that are
audible but match nothing cleanly, which is the classifier declining to
guess.

## Handing the rest to ambiscape

What happens between the songs is a soundscape question, not a music one.
The non-music spans are written to a folder `ambiscape analyze` reads as one
session:

```bash
musiscape segment  ~/video/concert -o ~/video/concert/analysis
ambiscape analyze  ~/video/concert/analysis/other
```

Neither package imports the other. Two conventions make the handover work:
the files are FLAC, lossless and about half the size of WAV and read
natively on both sides; and each name leads with a `YYYYMMDD_HHMMSS` stamp
from the recording's own clock, which is what recorders write and what
ambiscape reads. Without the stamp every span falls back to its file
modification time and the session has no timeline.

## Reading a concert's key and tempo

The two gates on the [[Methodology and Caveats]] page need care here rather
than obedience. Both are computed on whole-song statistics, and a
four-minute live take is the case they were not calibrated on.

`pulse_R` folds a whole song at one global period. A live band drifts, so
the resultant collapses even where the beat is steady, and a concert can
read below the 0.1 threshold song after song.

`chroma_entropy` is computed on a whole-song mean chroma. A full band in a
reverberant room flattens that average far more than the solo instrumental
material the threshold was calibrated on, so a concert sits near the
log2(12) ceiling throughout. That is not by itself evidence of no tonal
centre.

`musiscape.stability` measures both quantities per 20-second window instead,
and `key_agreement` and `tempo_agreement` ship beside the gated numbers.
They answer whether an estimate holds still across the track, which is a
narrower question than whether the music is tonal or pulsed, and one that
can actually be answered. The keyscape card shows the same thing visually: a
genuine tonal centre paints one colour across the whole triangle, where an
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

> A boundary is cheap to check and expensive to get wrong. The clips are
> written at 44.1 kHz for that reason. Listen to the first ten seconds of
> each.

## A recording without songs

When there is nothing to split --- one continuous improvisation --- the per-second time-course in
[[Time-Course and Foreground]] is the tool: windowed keys, harmonic change, pulse clarity, register
and timbre novelty, one row per second, with `musiscape timecourse <folder>` on the command line.

## Labelling the evening from AudioSet tags

The flatness classifier above is cheap and was calibrated on one camera-mic concert. It
hears loud rock as applause and noise music as "other", and on a nine-act concert the song
finder found seven pieces. With `ambiscape[ml]` installed (`pip install 'musiscape[tagging]'`),
`musiscape.tagging` labels the evening from PANNs posteriors instead:

```bash
musiscape segment ~/video/concert --method panns --device auto
```

```python
from musiscape import concert, tagging
from musiscape.io import load_recording
y, sr = load_recording("concert.mp4")
songs = concert.find_songs(["concert.mp4"])
res = tagging.segment_concert(y, sr, songs=songs, device="auto")
res["spans"]      # music / applause / voices / quiet / other, contiguous from 0 to the end
```

The chain: max over a group of AudioSet labels per class (choir, singing and the common
instruments count as music, because "Music" itself sits low on a capella and on a solo
instrument heard from the room), a weighted decision per frame with a level gate for
silence, a ten-second majority filter, run-length spans, per-class minimum durations,
`absorb_other` (loud sound that is neither speech, applause nor silence, beside music, is
the piece: laptop sets, noise music), snapping to the song finder's boundaries, and
`refine_music_onsets`, which moves each start back to where the sound begins so a click on
a piece does not land after the first note. Same span vocabulary as before, so the
timeline and the exports work unchanged. On the nine-act concert: nine of nine.

## Matching the setlist

```bash
musiscape segment ~/video/concert --setlist kjoreplan.docx      # writes setlist.json
```

`musiscape.setlist.load_setlist` reads a JSON list of acts or the first table of a `.docx`
running order (Nr. / Innslag / Låt / Medvirkende columns, the IMV *kjøreplan*).
`align_setlist(pieces, acts)` matches the pieces to the acts. Given only the audio the
match is by running order. Give it the transcribed introduction before each piece
(`{"id": ..., "intro": text}`, from any speech recogniser) and it matches the names the
host says, ignores the ones the host *thanks* (those belong to the act that just finished),
counts a name after "vær så god", "ved" or "I now call upon" extra, places the rest by running
order or continues the previous act, and reports the acts nobody was matched to as `not_detected`.
People match on a surname alone; a title of three or more capitalised words matches only as a
phrase, so its ordinary words do not fire on any speech; a name two acts share names neither; and
an introduction that names three or more acts is the programme being read out, which places the
piece by running order unless one of the names follows a hand-over cue.
On the same concert that recovered a reordered programme with two cancelled acts and one
participatory number that was never a piece. `act_title(act)` gives a display title.


## The whole pipeline: avsegmenter

[avsegmenter](https://github.com/fourMs/avsegmenter) runs the segmentation and the setlist alignment described
above together with MGT's video analysis (people on stage, camera cuts, videograms) and ambiscape's tagging,
adds speaker turns, and writes a web player with an advanced research view plus archival metadata (EBUCore,
IIIF, PREMIS, JAMS, METS, BagIt). For a concert or lecture video, start there.
