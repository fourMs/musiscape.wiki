In musiscape, every number carries a musical name, and every method states
where it stops working.

## Interpretable features vs. embeddings

The descriptor set (note density, brightness, inharmonic texture, dynamics,
pitch-class statistics, pulse clarity, Schaeffer proxies) is a deliberate
trade against embedding models. We accept weaker raw similarity in exchange
for axes that can be argued about. A surprising category or landscape
position can be traced to specific, auditable measurements.

## Key estimation

Keys are estimated by Krumhansl–Schmuckler correlation on harmonic chroma, with Temperley's
(2007) key profile. The estimate is indicative, and only that for drones (a single sustained pitch class correlates with
several key profiles at once).

With Krumhansl and Kessler's profile, against Essentia's key, as AcousticBrainz computed it for the same MusicBrainz recordings in the
first test collection (about 10,000 pairs), musiscape gave the same key in 36% of cases, and the
same or a close key (fifth, relative, parallel) in 64%. Two AcousticBrainz analyses of the same
recording agree with each other in 74% of cases, so the gap is mostly the estimator. `key_conf`
ranks the estimates usefully: the same key in 23% of the lowest third and 51% of the highest. Read
a key with its `key_conf`, and the tempo with `tempo_agreement`, which ranks the tempo the same
way (41% and 74% within 4% of Essentia's).

The profile matters more than the implementation. On the mean chroma of 817 classical recordings
whose title names their key ("in G minor", "B-Dur"), Krumhansl and Kessler's profile
gave the title's key in 42% of cases and Temperley's (2007) in 56%; where only one of the two was
right, Temperley's was right 135 times and Krumhansl's 22. Profiles drawn from how often pitch
classes occur in music did better than those from listeners' ratings, and the order was the same
against AcousticBrainz. Temperley's is therefore the default; `profile="krumhansl"` gives the other. A movement can be in
another key than the work its title names, so no profile can reach 100% on this test.

The chroma depends on librosa's tuning estimate, made over the whole signal in steps of a hundredth
of a bin at 36 bins per octave. An estimate near half a bin sits at the wrap-around: on one 20-minute
track in a large collection it was 0.49, a 2.6% change in the harmonic signal turned it into -0.49,
and the estimated key moved from A# minor to C# major. Tonal material away from the wrap is not
affected; a key with a low `key_conf` on a long or untempered recording should be read with this in
mind. Fixing the tuning, or reporting how close the estimate sits to the wrap, is open.

## Dynamics—two timescales

- `dyn_range_db`: the spread of frame levels (95th minus 10th percentile), the macro dynamics between quiet and loud sections of a track.
- `crest_db` and `rms_dbfs`: peak-to-RMS ratio and RMS level, the micro dynamics that peak limiting flattens. In rock and pop of one CD collection released 1980 to 2008, peak-to-RMS fell from a median 18.7 dB in the 1980s to 14.1 dB in 1997 to 2002 and RMS level rose 6.5 dB, while `dyn_range_db` did not move. Use these two for questions about mastering.

## Tempo and pulse—two numbers, kept apart

- `pulse_R` (circular pulse clarity): onsets folded at the dominant
  period, strength-weighted resultant length. 0 = free rubato, 1 =
  metronomic. The period is chosen among the envelope-ACF peak, its double,
  and its half, third and quarter by maximising R, since folding at the
  beat lets eighths and sixteenths between beats cancel the resultant. The
  chosen period is then refined within half an ACF frame: over a
  four-minute track the error of a whole-frame lag turns the phase round,
  and a metronome at 97.3 BPM scored 0.19 without it.
- `pulse_R_null`: the R that the same number of onsets, with the same
  strengths, score at random times over the same span (about 0.05 to 0.15
  for four minutes). Any search for the best period raises R a little on
  noise; the null measures by how much. `has_pulse(feat)` is
  `pulse_R >= 2 * pulse_R_null`. On 24 tracks of a CD collection, pop,
  dance and electronic tracks scored 2 to 9 times their null, rubato piano
  and free jazz about 1.
- `tempo_bpm` (displayed on cards): librosa's perceptually-weighted
  estimate, targeting the *felt* beat. Phase
  concentration peaks at the tatum (a strummed ballad measured
  185 where the felt beat is ~92), so the lock metric and the display
  tempo must not be the same number.
- Caveats: a single global period conflates slow tempo drift with true
  rubato. Cards prefix the tempo with `~` when `has_pulse` is false.
- The 120 BPM prior. librosa weighs candidate tempi by a log-normal prior
  centred at 120 BPM, which pulls estimates towards 120 from both sides, often
  at ratios that are not octaves. On the public Ballroom set it put 43% of the
  estimates at 120 to 130 BPM against 23% of the annotated tempi, moving
  waltzes at 87 BPM there by 3:2; on GiantSteps Tempo it moved trance at 139
  BPM to 112 and drum and bass at 174 to 117. Octave-tolerant scoring does not
  count these errors. `features.estimate_tempo` therefore uses a flat prior
  over 30 to 300 BPM and folds the estimate by octaves into 80 to 160 BPM: the
  errors that are wrong even with octaves and thirds allowed fall from 30% to
  14% on Ballroom and from 52% to 18% on GiantSteps, and the estimates within
  4% rise from 53% to 59% and from 45% to 59%. Music faster than 160 BPM is
  reported at half its tempo, an octave error by design. A tempo is still
  read only where `has_pulse` holds.

## Song segmentation in a continuous recording

Songs are separated from applause by spectral flatness, not level, since an
enthusiastic room is as loud as the band. The threshold comes from the
recording's own bimodal distribution (Otsu on log-flatness), used only when
the two classes are separated and populated, so a single-mode
recording is not cut in half by a method that always returns an answer.
Details in [[Concerts and Long Recordings]].

The method has two limits. The concert clock treats camera files as butted
together, so it drifts behind wall time by however long the changeovers
took, and that gap is not recoverable from the audio. The segmenter
reports where the music was, never what it was called. Matching songs to a
setlist is a listening task, and it is the moment a wrong boundary becomes
obvious.

## Both gates are whole-song statistics

`pulse_R` and `chroma_entropy` are the two descriptors that answer even
when there is nothing to answer, and the feature module gates on them for
good reason. On live concert material both gates fire, and on that material
both are misleading, because both are computed over a whole song.

`pulse_R` folds an entire take at one global period. A live band drifts, so
the resultant collapses even where the beat is steady. On a reference
concert, seven of eight songs read below the 0.1 threshold, although all
of them had an audible beat. A single global period conflates drift with
rubato, and on a 4-minute live take that is the common case.

`chroma_entropy` is computed on a whole-song mean chroma. A full band in a
reverberant room flattens that average far more than the solo instrumental
catalogue the threshold was calibrated on, so a concert sits near the
log2(12) ceiling song after song regardless of how tonal it is.

Neither gate should be discarded, since both catch real artefacts on real
material. When they fire on music that has been listened to, measure again at
a shorter timescale before believing them. `musiscape.stability` does
that, and its `key_agreement` and `tempo_agreement` ship beside the
gated numbers. On the reference concert they agreed with the keyscape card,
disagreed with the gates, and distinguished songs the gates had lumped
together as equally unreliable.

## The measure that is not there

There is no single number for "does this track have a pulse". Applause is
rhythmic, so no statistic of periodicity alone distinguishes an audience
from a band, however cleanly it may separate synthetic examples. See
[[Concerts and Long Recordings]].

## Schaeffer proxies (TARTYP & TARSOM)

Object segmentation is onset-bounded. Mass comes from spectral-flatness
thresholds and centroid drift, and facture from duration and 4–20 Hz envelope
modulation. The seven TARSOM criteria are signal proxies (see the
[docs table](https://fourms.github.io/musiscape/guide/schaeffer/)).
The proxies have three limits:

1. Schaeffer's categories are acts of reduced listening, and a flatness
   threshold is not. The cards are machine-made drafts for the ear, in the
   spirit (not the practice) of Thoresen's aural sonology.
2. Thresholds are calibrated on tonal instrumental corpora, and
   electroacoustic material will stress them.
3. The TARTYP grid is the simplified 3×3 of balanced objects. Redundant
   and eccentric classes (homogeneous drones, pedals, large objects) are a
   planned extension. Long drones currently stretch "held N/Y".

## Onset handling

librosa's peak-picker normalises noise into "onsets" on near-featureless
signals, so all onset-dependent measures apply an absolute onset-strength
floor (real attacks measure O(1–10) in dB-difference units, numerical
noise O(0.01)).

## Prior work

Manual Schaeffer-style visualisation has a long tradition (Thoresen's
aural sonology and its EAnalysis plug-in, INA-GRM's Acousmographe);
automatic TARTYP classification exists as research (Frisk 2025, MTG
morphological description, Lartillot's surveys of computational
electroacoustic analysis). musiscape adds the assembled,
batch-capable pipeline: segmentation → classification → rendered per-track
cards for whole collections, as an open tool.
