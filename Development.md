## Architecture

```
src/musiscape/
  io.py           Collection / Album / Track — folder-shaped data model,
                  plus recording loading (audio and video, via ffmpeg)
  concert.py      songs inside a continuous recording; cross-file joins
  stability.py    per-window agreement of the key and tempo estimates
  pdfreport.py    summary table + a figure page per track, one PDF
  features.py     per-track interpretable descriptors (cached features.json)
  corpus.py       album stats, PCA landscape, similarity, tonal spread
  categorize.py   k-means + silhouette, self-describing signatures
  figures.py      fingerprints, landscape, affinity (CVD-safe palette)
  thumbnails.py   17 card styles, contact sheets, posters
  sonic.py        ~12 s audio summaries per track, album medleys
  report.py       everything → per-collection README.md
  collection.py   features and catalogue tables in one DuckDB file; read-only queries
  mcp_server.py   musiscape-mcp: the database served to a language model over MCP
  embed.py        CLAP audio–text vectors of recordings, for search by sound and words
  genres.py       free-text genre tags mapped to MusicBrainz genre names
  music.py        tempogram, chromagram, pulse clarity, fifths-circle
                  statistics, TARTYP profile
  cli.py          probe|extract|fingerprint|landscape|categorize|report|
                  thumbnails|poster|sonic|segment|figures|pdf
```

musiscape requires `micromotion>=1.8.0`, which owns the circular statistics
that `music.py` builds on, and none of them is re-implemented here. ambiscape is
optional, through the `tagging` extra (`ambiscape[ml]>=0.50`), and only
`tagging.py` imports it.

`segment` is the one verb that does not open a collection first, since a folder of
camera files holds no audio files at all. It reads recordings and *writes* a
collection (see [[Concerts and Long Recordings]]).

## Testing

`pytest tests/` runs end-to-end on a synthetic two-album collection (plucked
vs. drone) whose ground truth is known: features must separate the albums,
clustering must recover them, every card style must render, and the report must
build. The fixtures are adversarial by design, and a new feature
should extend them before it extends the code.

## Release process

CI (`ci.yml`) runs the suite on Python 3.10, 3.12, 3.13 and 3.14 on every push.
To release, bump `__version__` in `src/musiscape/__init__.py` (the single
source of truth, which `pyproject.toml` reads via `dynamic = ["version"]`),
commit, tag `vX.Y.Z`, push, and
create a GitHub release. `python-publish.yml` then builds and uploads to
PyPI via trusted publishing (environment `pypi`, no tokens). Docs deploy to
GitHub Pages from `main` via `docs.yml` (mkdocs-material + mkdocstrings).

## Roadmap

- Full-TARTYP classes: homogeneous (Hn/Hx), pedals, eccentric large
  objects, which together are approximately Thoresen's fifteen cardinal
  cases.
  Drones deserve better than "held N".
- `[tags]` extra: mutagen-based metadata enrichment.
- Optional embedding-based categorisation (`[embed]`) alongside the
  interpretable mode.
- Arc-diagram and keyscape tuning options, and per-album TARSOM summaries.
- Questions to a collection, beyond SQL and CLAP: `musiscape.link` for carrier identifiers, AcoustID fingerprints and
  MusicBrainz, Wikidata and authority-file lookups, each answer with its route and evidence.
- A `clip` tool in `musiscape-mcp`, so that an answer can be listened to.
- A better key estimate: on the first test collection it agreed with Essentia's half as often as
  Essentia agrees with itself across copies. Try other key profiles (Temperley, EDMA) and
  windowed voting against the AcousticBrainz pairs before changing the default.
