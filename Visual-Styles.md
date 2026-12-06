A track becomes one card: a main representation, a title bar (track,
album, duration, key · bpm), and a waveform strip. There are seventeen styles, chosen with
`musiscape thumbnails <folder> --style <name>`. Examples here are rendered
from a synthetic demo collection (arpeggios, drones, strummed chords).

## Spectrogram family

| Style | Shows |
|---|---|
| `mel` (default) | timbre & texture |
| `chroma` | harmony over time (12 pitch classes) |
| `tempo` | rhythmic periodicity (diffuse = rubato) |
| `combo` | all three stacked |

![combo](img/style_combo.png)

## Colour codes

- `barcode`: harmony as colour: hue = position on the circle of fifths,
  saturation = tonal focus, brightness = loudness
- `wave`: the Freesound-style amplitude envelope, coloured by spectral
  centroid

![barcode](img/style_barcode.png)
![wave](img/style_wave.png)

## Structure

- `ssm`: a self-similarity matrix, so that form reads as texture
- `trajectory`: the piece as a smoothed path through its own timbre space
  (a PCA of the MFCC frames), coloured from start to end
- `keyscape`: a Sapp-style multi-scale key triangle
- `arcs`: Shape-of-Song repetition arcs mined from the self-similarity
  structure

![trajectory](img/style_trajectory.png)
![keyscape](img/style_keyscape.png)
![arcs](img/style_arcs.png)

## Circular forms

- `vinyl`: a tonality disc (one revolution, harmony as hue, loudness as
  radius) over a Freesound waveform strip
- `spiral`: a Shepard-helix pitch map (angle = pitch class, radius =
  octave), the only view showing register
- `tonnetz`: the harmony's path on the circle-of-fifths plane

![vinyl](img/style_vinyl.png)
![spiral](img/style_spiral.png)

## Rhythm

`rhythm` draws a Poincaré portrait of successive inter-onset intervals, with
a beat-wheel inset showing onset phases and the pulse-clarity resultant
arrow.

![rhythm](img/style_rhythm.png)

## Stereo field

`stereo` draws a pan-by-frequency spectrogram (blue = left, red = right, ink
strength = energy) with a goniometer inset, over a width-and-correlation
timeline. For multichannel and ambisonic material use ambiscape.

![stereo](img/style_stereo.png)

## Schaefferian pair

- `schaeffer`: a TARTYP object timeline (mass lanes × facture marks plus a
  duration-share grid)
- `tarsom`: the seven morphological criteria as a centre–periphery rose
  (centre = tonic/dark/smooth/… poles)

See [[Methodology and Caveats]] for what these can and cannot claim.

![schaeffer](img/style_schaeffer.png)
![tarsom](img/style_tarsom.png)

## Posters

`musiscape poster <folder>` stacks all tracks as harmony barcodes, and
`--style vinyl` lays the collection out as a grid of tonality discs. Albums
read as colour families either way.

![poster](img/poster.png)

## Sonic thumbnails

`musiscape sonic <folder>` is the audible counterpart: a ~12 s montage per
track (most representative passage, climax, most contrasting energetic
section, chronological, crossfaded) plus a medley file per album, so a
collection can be browsed by ear as well as by eye.
