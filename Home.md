![A collage of musiscape outputs: mel spectrogram, chromagram and piano-roll transcription of a piano recording, a tempogram, a self-similarity matrix, a keyscape and spiral and tonnetz views](https://raw.githubusercontent.com/fourMs/musiscape/main/docs/img/musiscape_readme.png)

A Python toolbox for analysing large music collections and long music
recordings. Most tools answer the question *"what is this track?"*.
musiscape answers "what is this collection?", and in a concert recording
it first finds the songs, so the same tools apply to a live set.

- 📦 [PyPI](https://pypi.org/project/musiscape/): `pip install musiscape`
- 📖 [Documentation](https://fourms.github.io/musiscape/)
- 🧰 Sibling of [ambiscape](https://github.com/fourMs/ambiscape) (soundscapes)

## Wiki contents

- [[Visual Styles]]: the 17 thumbnail card styles and two poster
  modes, with examples
- [[Concerts and Long Recordings]]: finding the songs inside a live set,
  and reading their key and tempo
- [[Time-Course and Foreground]]: the per-second pitch, harmony, pulse and
  timbre of a recording without songs, proxies for which sound leads, and
  piano transcription to notes
- [[Questions to a Collection]]: the collection as a database a language
  model can query, through the `musiscape-mcp` server
- [[Methodology and Caveats]]: what the numbers mean, and where they
  stop meaning it
- [[Case Study: A Harp Catalogue]]: the 5-album, 57-track corpus
  the toolbox was developed on
- [[Development]]: architecture, testing, release process, roadmap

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

A collection of thousands of tracks takes hours, and the run can be stopped at any time: by Ctrl-C, a reboot or a drive that drops off. Every finished track is saved at once in `analysis/features.partial.jsonl`, and the same command run again continues where it stopped.

A live recording is not a collection until it is cut into songs:

```bash
musiscape segment ~/video/concert -o ~/video/concert/analysis
musiscape report  ~/video/concert/analysis/songs
```

> Combine it with listening.

## The other fourMs toolboxes

The toolboxes are separate packages with separate release cycles. musiscape needs none of the
others installed to do anything it documents.

They are meant to be combined, so a measure appearing in more than one of them has a single
owner and a single implementation. Circular statistics belong to `micromotion`, and musiscape
imports pulse clarity, fifths-circle centres and the Rayleigh test from there. Moving a measure
between toolboxes, or computing it in two of them, gives the same number, and every package
tests that against the owning implementation.

| Toolbox | What it is for | Docs |
|---|---|---|
| [Musical Gestures Toolbox](https://github.com/fourMs/MGT-python) (`musicalgestures`) | video and audio: motiongrams, videograms, motion analysis from ordinary video | [wiki](https://github.com/fourMs/MGT-python/wiki) |
| [ambiscape](https://github.com/fourMs/ambiscape) | soundscapes: the sonic ambience of a place | [wiki](https://github.com/fourMs/ambiscape/wiki) |
| [micromotion](https://github.com/fourMs/micromotion) | human micromotion: standstill, sway, quantity of motion | [wiki](https://github.com/fourMs/micromotion/wiki) |


## Citing musiscape

The package is archived on Zenodo. Cite the CONCEPT DOI, which always resolves to the newest
version: [10.5281/zenodo.21964192](https://doi.org/10.5281/zenodo.21964192).

Where the exact behaviour matters, name the version used as well. The version DOIs are
listed on the [Zenodo record](https://doi.org/10.5281/zenodo.21964192). `CITATION.cff` in the
repository carries the same information in machine-readable form.

## Reuse and boundaries

The README lists the parts of this toolbox that work on their own, under "Reusable parts", and states what the toolbox does not do, with the packages that do it. To combine it with a toolbox outside the fourMs family, convert at the boundary. A pandas DataFrame is the common currency, and Kinetics Toolkit's `TimeSeries` and MNE's `Raw` both convert to and from one.
