musiscape's core commitment: every number carries a musical name, and
every method states where it stops working. This page collects the honesty
notes in one place.

## Interpretable features vs. embeddings

The descriptor set (note density, brightness, inharmonic texture, dynamics,
pitch-class statistics, pulse clarity, Schaeffer proxies) is a deliberate
trade against embedding models: weaker raw similarity, in exchange for
axes that can be argued about. If a category or a landscape position
surprises you, you can trace it to specific, auditable measurements.

## Key estimation

Krumhansl–Schmuckler correlation on harmonic chroma. Reliable for tonal
material; indicative only for drones (a single sustained pitch class
correlates with several key profiles at once).

## Tempo and pulse—two numbers, kept apart

- `pulse_R` (circular pulse clarity): onsets folded at the dominant
  period, strength-weighted resultant length. 0 = free rubato, 1 =
  metronomic. The period is chosen among the envelope-ACF peak and its
  metrical octaves by maximising R, since folding at an octave-off period
  cancels the resultant.
- `tempo_bpm` (displayed on cards): librosa's perceptually-weighted
  estimate, targeting the *felt* beat. The distinction matters: phase
  concentration genuinely peaks at the tatum (a strummed ballad measured
  185 where the felt beat is ~92), so the lock metric and the display
  tempo must not be the same number.
- Caveats: a single global period conflates slow tempo drift with true
  rubato; cards prefix the tempo with `~` when `pulse_R < 0.1`.

## Song segmentation in a continuous recording

Songs are separated from applause by **spectral flatness**, not level: an
enthusiastic room is as loud as the band. The threshold comes from each
recording's own bimodal distribution (Otsu on log-flatness), used only when
the two classes are both separated and populated, so a single-mode
recording is not cut in half by a method that always returns an answer.
Details and the guards in [[Concerts and Long Recordings]].

Two honest limits. The concert clock treats camera files as butted
together, so it drifts behind wall time by however long each changeover
took, and that gap is not recoverable from the audio. And the segmenter
reports where the music was, never what it was called: matching songs to a
setlist is a listening task, and it is the moment a wrong boundary becomes
obvious.

## Both gates are whole-song statistics

`pulse_R` and `chroma_entropy` are the two descriptors that answer even
when there is nothing to answer, and the feature module gates on them for
good reason. On live concert material both gates fire, and on that material
both are misleading — because each is computed over a whole song.

`pulse_R` folds an entire take at *one* global period. A live band drifts,
so the resultant collapses even when the beat is rock steady: on a
reference concert, seven of eight songs read below the 0.1 threshold while
their inter-beat intervals varied by only 3.9–7.0%. The docstring already
says a single global period conflates drift with rubato; on a four-minute
live take that is the common case, not the edge case.

`chroma_entropy` is computed on a whole-song mean chroma. A full band in a
reverberant room flattens that average far more than the solo instrumental
catalogue the threshold was calibrated on, so a concert sits near the
log2(12) ceiling song after song regardless of how tonal it is.

Neither gate should be discarded — they catch real artefacts on real
material. But when they fire on music you have listened to, measure again
at a shorter timescale before believing them. `musiscape.stability` does
exactly that, and its `key_agreement` and `tempo_agreement` ship beside the
gated numbers. On the reference concert they agreed with the keyscape card,
disagreed with the gates, and distinguished songs the gates had lumped
together as equally unreliable.

## The measure that is not there

There is no single number for "does this track have a pulse", and the
absence is a result rather than an omission. Three candidates were built
and measured; see [[Concerts and Long Recordings]] for the numbers. The
short version: applause is rhythmic, so no statistic of periodicity alone
distinguishes an audience from a band, and one that appeared to on
synthetic material stopped doing so on a real room.

## Schaeffer proxies (TARTYP & TARSOM)

Object segmentation is onset-bounded; mass comes from spectral-flatness
thresholds and centroid drift, facture from duration and 4–20 Hz envelope
modulation; the seven TARSOM criteria are signal proxies (see the
[docs table](https://fourms.github.io/musiscape/guide/schaeffer/)).
Three honest limits:

1. Schaeffer's categories are acts of reduced listening; a flatness
   threshold is not. The cards are machine-made drafts for the ear, in the
   spirit (not the practice) of Thoresen's aural sonology.
2. Thresholds are calibrated on tonal instrumental corpora; electro-
   acoustic material will stress them.
3. The TARTYP grid is the simplified 3×3 of balanced objects; redundant
   and eccentric classes (homogeneous drones, pedals, large objects) are a
   planned extension. Long drones currently stretch "held N/Y".

## Onset handling

librosa's peak-picker normalises noise into "onsets" on near-featureless
signals; all onset-dependent measures apply an absolute onset-strength
floor (real attacks measure O(1–10) in dB-difference units, numerical
noise O(0.01)).

## Prior work

Manual Schaeffer-style visualisation has a long tradition (Thoresen's
aural sonology and its EAnalysis plug-in, INA-GRM's Acousmographe);
automatic TARTYP classification exists as research (Frisk 2025; MTG
morphological description; Lartillot's surveys of computational
electroacoustic analysis). musiscape's contribution is the assembled,
batch-capable pipeline: segmentation → classification → rendered per-track
cards for whole collections, as an open tool.
