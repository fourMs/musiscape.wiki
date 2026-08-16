musiscape assumes one file is one track. A concert breaks that assumption:
one long recording holds a sequence of songs, and it usually arrives as
several files, because the camera split at a size limit partway through
the evening.

Analysed as it arrives, such a recording averages a whole evening into a
single key and a single tempo — which is to say, into nothing. `segment`
finds the songs first.

```bash
musiscape segment ~/video/concert -o ~/video/concert/analysis
musiscape report  ~/video/concert/analysis/songs
```

The folder `segment` writes is an ordinary collection. Every other verb
accepts it.

## Flatness, not level

The obvious cue for "the song has ended" is that it got quiet. It is the
wrong cue. An enthusiastic room is as loud as the band, and a hall between
songs is not silent — on the material this was developed on, applause
peaked within 3 dB of the music.

**Spectral flatness** separates them cleanly. Applause is broadband noise
and measures flat; played music is tonal and measures roughly an order of
magnitude lower. On a 53-minute concert recorded to a camera's built-in
microphone:

| | level | spectral flatness |
|---|---|---|
| songs | ≈ −20 dB | 0.001 – 0.006 |
| applause, talk, room | −27 to −40 dB | 0.02 – 0.07 |

The two form distinct modes, so the threshold is taken from each
recording's own distribution by Otsu's method on log-flatness rather than
from a fixed number. The *ratio* survives a change of room and microphone;
the absolute values do not.

## Two guards, and why each exists

**Otsu always answers.** Hand it a recording with a single mode — a
rehearsal tape that is music throughout — and it still returns a threshold,
cutting a continuous take in half and inventing a boundary. The split is
therefore believed only when the two classes are both *separated* (at least
0.7 decades apart) and *populated* (neither below 5% of frames). Failing
either, the flatness test is dropped rather than invented and level alone
decides.

**Separation alone is not bimodality.** A single stray frame far from an
otherwise single spike separates the class means beautifully, which is why
the population test is there and not merely belt-and-braces.

**The threshold is the winning bin's upper edge, not its centre.** A sharp
spike puts many frames at one value; a centre-valued cut puts half of them
on each side and halves the spike itself. This was found by a test, not by
reading the code.

## One concert, several files

Files are read in name order — cameras number sequentially, so that is
playing order. A span running to the end of one file and resuming at the
start of the next is **one song**, because the camera split at a size
limit, not at a musical boundary.

The order of operations matters: the cross-file join happens *before* the
minimum-length test. A song the camera cut ten seconds before its end is
then a whole song, where testing first would have discarded both halves as
fragments.

Times are reported on a **concert clock** that runs from the start of the
first file and treats the files as butted together. A camera that stops and
restarts loses a few seconds at each join — on the reference material, 25 s
and 13 s — and that loss is not recoverable from the audio. The clock
therefore drifts behind wall time by however long the changeovers took, and
the manifest's `parts` carry the true offsets into each source file.

## Reading a concert's key and tempo

The two gates on the [[Methodology and Caveats]] page need *care* here, not
obedience. Both are computed on whole-song statistics, and a four-minute
live take is exactly the case they were not calibrated on.

**`pulse_R` folds a whole song at one global period.** A live band drifts,
so the resultant collapses even when the beat is rock steady. On the
reference concert, seven of eight songs read below the 0.1 threshold while
every one of them had an audible beat. What the number reports there is the
drift, not the absence of a pulse.

`tempo_agreement` asks the answerable version of the question — does the
windowed tempo estimate hold still — rather than "is there a beat", which
is the one below that nothing here answers.

**`chroma_entropy` is computed on a whole-song mean chroma.** A full band
in a reverberant room flattens that average far more than the solo
instrumental material the threshold was calibrated on, so a concert sits
near the log2(12) ceiling song after song. That is not by itself evidence
of no tonal centre.

`musiscape.stability` measures both quantities per 20-second window
instead, and `key_agreement` / `tempo_agreement` now ship beside the gated
numbers. On the reference concert these agreed with the **keyscape** card
and disagreed with the gate: one song put all ten of its windows in B major
and painted a single colour across the whole keyscape triangle, while
another scattered across seven keys and painted a patchwork. The gate had
called both unreliable. The songs genuinely differ, and it is worth knowing
which is which.

## The pulse gate that does not exist

Nothing reports whether a track *has* a beat. Two candidates were built and
measured against this concert, and both failed:

| measure | songs | applause & room tone |
|---|---|---|
| beat salience (onset strength at tracked beats / track mean) | 1.58 – 1.93 | 1.50 – 1.67 |
| tempogram peak prominence | 1.09 – 1.62 | 1.07 – 1.24 |

Both look decisive on synthetic material — a click train scores above 13 on
the first, white noise about 1.2 — and both overlap on the real thing. An
inter-beat regularity number failed earlier and more simply: `beat_track`
fits one global grid, so a 120 BPM click train and a 120-then-80 train come
back with beats 0.5 s apart either way. The number cannot move.

The reason is not a defective measure. **Applause is rhythmic.** A room
clapping in near-unison has a periodic onset envelope, and no statistic of
periodicity alone will separate it from a band — which is exactly why
`segment` sorts the two by spectral flatness instead.

For a single track, read the tempogram: `musiscape figures --width 1920`
draws it with a labelled BPM axis, where a bright band holding level across
the width is a steady tempo and one that bends is a band speeding up.

> A boundary is cheap to check and expensive to get wrong. The clips are
> written at 44.1 kHz for exactly that reason. Listen to the first ten
> seconds of each.
