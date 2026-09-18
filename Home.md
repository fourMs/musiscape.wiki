A Python toolbox for analysing large music collections and long music
recordings. Existing tools answer the question *"what is this track?"*.
musiscape answers "what is this collection?", and for a concert recording
it finds the songs inside first so the same tools apply to a live set.

- 📦 [PyPI](https://pypi.org/project/musiscape/)—`pip install musiscape`
- 📖 [Documentation](https://fourms.github.io/musiscape/)
- 🧰 Sibling of [ambiscape](https://github.com/fourMs/ambiscape) (soundscapes)

## Wiki contents

- [[Visual Styles]]—the seventeen thumbnail card styles and two poster
  modes, with examples
- [[Concerts and Long Recordings]]—finding the songs inside a live set,
  and reading key and tempo once you have
- [[Time-Course and Foreground]]—the per-second pitch, harmony, pulse and
  timbre of a recording without songs, proxies for which sound leads, and
  piano transcription to notes
- [[Methodology and Caveats]]—what the numbers mean, and where they
  stop meaning it
- [[Case Study: A Harp Catalogue]]—the five-album, 57-track corpus
  the toolbox was developed on
- [[Development]]—architecture, testing, release process, roadmap

## The one-command version

```bash
pip install musiscape
musiscape report ~/Music/my-collection
```

produces `analysis/README.md` with an album table (note density,
brightness, dynamics, minor-key share, internal consistency, key-space
clustering), overview figures, self-explaining categories, and the corpus
extremes. Then browse the pieces visually:

```bash
musiscape thumbnails ~/Music/my-collection --style combo
musiscape poster     ~/Music/my-collection
```

A live recording is not a collection until it is cut into songs:

```bash
musiscape segment ~/video/concert -o ~/video/concert/analysis
musiscape report  ~/video/concert/analysis/songs
```

> Combine it with listening.

## The other fourMs toolboxes

Separate packages with separate release cycles. Each runs on its own: musiscape needs none of
the others installed to do anything it documents.

They are still meant to be combined, so any measure appearing in more than one of them has a
single owner and a single implementation. Circular statistics belong to `micromotion`, and
musiscape imports pulse clarity, fifths-circle centres and the Rayleigh test from there rather
than keeping a copy. Moving a measure between toolboxes, or computing it in two of them, gives
the same number, and each package tests that against the owning implementation.

| Toolbox | What it is for | Docs |
|---|---|---|
| [Musical Gestures Toolbox](https://github.com/fourMs/MGT-python) (`musicalgestures`) | video and audio: motiongrams, videograms, motion analysis from ordinary video | [wiki](https://github.com/fourMs/MGT-python/wiki) |
| [ambiscape](https://github.com/fourMs/ambiscape) | soundscapes: the sonic ambience of a place | [wiki](https://github.com/fourMs/ambiscape/wiki) |
| [micromotion](https://github.com/fourMs/micromotion) | human micromotion: standstill, sway, quantity of motion | [wiki](https://github.com/fourMs/micromotion/wiki) |


## Citing musiscape

The package is archived on Zenodo. Cite the CONCEPT DOI, which always resolves to the newest
version: [10.5281/zenodo.21948999](https://doi.org/10.5281/zenodo.21948999).

Where the exact behaviour matters, name the version you ran as well — version 0.5.0 is
[10.5281/zenodo.21949000](https://doi.org/10.5281/zenodo.21949000). `CITATION.cff` in the
repository carries the same information in machine-readable form.

## Reuse and boundaries

The README lists the parts of this toolbox that work on their own, under "What you can reuse", and states what the toolbox does not do, with the packages that do it. When you combine it with a toolbox outside the fourMs family, convert at the boundary: a pandas DataFrame is the common currency, and Kinetics Toolkit's `TimeSeries` and MNE's `Raw` both convert to and from one.
