A collection analysed by musiscape can be asked questions in words. The features go into one
DuckDB database, a language model reads its schema and writes SQL, and the numbers in the answer
come from the database rather than from the model's memory.

## Three kinds of question

- Counting and filtering: how many tracks in a minor key, the median level of a decade, the
  album with the brightest sound. These are SQL over the `recordings` table, and they are what
  the database and the `musiscape-mcp` server answer today.
- Questions about the sound in words ("slow, quiet pieces with a clear pulse") or by example
  ("tracks like this one"). These use CLAP vectors stored beside the descriptors
  (`musiscape.embed`, `collection.add_embeddings`) and the server's `similar` tool. A question
  can combine both: `similar` for the sound, with an SQL condition for the year or the genre.
- Questions about people and works (composers, dates of composition). These need the recordings
  linked to MusicBrainz and Wikidata first, as tables in the same database.

## Genre tags

Tags are typed by people and ripping software, and one genre comes in many spellings: in the first
test collection hip-hop had more than twenty. A search scored against tags, or a question that
filters on them, undercounts until the tags are mapped to one vocabulary. `musiscape.genres`
maps them to MusicBrainz's genre names, which also makes them comparable with the genres
MusicBrainz gives a matched release. Tags that name no genre ("Other", a country, "Acoustic")
stay unmapped rather than being guessed.

## Three routes to an identity

A recording's identity can come from its tags, from matching its album to a catalogue release,
and from its audio, through a Chromaprint fingerprint looked up at AcoustID (`musiscape.link`).
Each fails differently: tags are typed by people, an album match can pick the wrong release and
then misname every track on it, and an AcoustID link to MusicBrainz is a user's claim. Checking
each route against the others finds the errors of all three. On the first test collection the
fingerprint more than doubled the recordings with a MusicBrainz identity (from 40% to 86%), and
following those to MusicBrainz's works named the composer for about 2,100 classical recordings,
three quarters of which named no composer in any tag. Where the routes disagreed, the cause was
on both sides: Mendelssohn tagged as Beethoven, and whole albums matched to the wrong release.

## Column comments carry the answers

A local model answers from the schema and the column comments, so a gap in a comment shows up as
a wrong answer. On the first test collection Qwen 3 14B went from 23 to 25 of 25 questions as
comments were added: genre names are lower case, a lookup table has several rows per recording,
a high AcoustID score can come with no linked recording, and a catalogue of files counts copies.
The model gave the same SQL on repeated runs, so each change in score came from a change in the
database. When a model answers wrongly, read its query and fix the comment it lacked, then ask
again.

## A map before a question

A map of the whole collection shows what is there before anyone asks: where the classical
recordings sit, which genres form islands of their own, and which recordings carry no tag but sit
among tagged ones. `musiscape map collection.duckdb` draws one from the CLAP vectors. On the
first test collection, classical, jazz and hip hop formed islands, and pop, folk and country
mixed in the middle. A map flattens 512 dimensions to two and loses most of the arrangement:
41% of a recording's nearest neighbours stay its neighbours, and nothing but nearness can be
read. The check that comes with it says so in numbers, against shuffled tags as a control.

The page also draws albums as outlines, plays the collection's growth year by year, and finds a
sound path: pick two recordings and it lays a chain of near neighbours between them, so that one
can listen from one to the other in small steps. On the first test collection a path from a jazz
trio to a folk-rock band took nine steps through progressive rock, soul and singer-songwriter
recordings. Albums there spread a quarter as much as random sets of the same size.

## Setting it up

```bash
pip install "musiscape[qa]"
musiscape extract ~/Music/my-collection
python -c "from musiscape import collection; collection.build_database('collection.duckdb', '$HOME/Music/my-collection/analysis/features.json')"
claude mcp add collection -- musiscape-mcp --db "$PWD/collection.duckdb"
```

Catalogue tables, MusicBrainz matches and lists of failed files go in as `tables=` and are joined
in `views=`; the guide page "Questions to a collection" in the documentation shows how.

## What keeps the answers honest

- The column comments. Each descriptor says what it measures and when it fails: tempo means
  nothing without `has_pulse`, a key estimate means nothing when `chroma_entropy` is near its
  maximum of 3.585 bits. A model that reads the schema reads these.
- The instructions of the server ask for the query and the number of recordings behind each
  figure, so an answer can be checked by running the query again.
- The notes on a result. A grouped row whose group is missing, or an empty or zero result, comes
  back with a note saying what it probably means. A small model does not question its own
  result, so the server does.
- The connection is read-only and cannot reach files or the network, so the model can be given
  the tool without being given the machine.

## Testing a model

Write questions whose answers a reference query computes, put them to the model, and score with
`collection.results_agree`. Score again whenever the model, the prompt or the schema changes. In the
first such test, a small local model (Qwen 2.5, 7B) got the simple counts right and went wrong in
two ways: it ranked the missing value as if it were one (the commonest composer came out as no
composer), and it queried the base table where the column it needed was in a view. Rules against
both in the server's instructions changed little. Allowed to explore with the tools, the same
kind of model ran one query and accepted it, and turned a caveat in the instructions ("trust the
key only where the chroma is not flat") into a filter of its own that left no recordings. A small
model does not check its own work, so the checks belong in the server (the notes on a result) and
the caveats in the column comments, not in the instructions. Write questions that cannot be read two ways: "recordings" and "files" differ
where a collection holds copies.

## Which local model

Qwen 3 14B is the default: on the first test collection it answered nearly as well as Claude,
entirely on a 12 GB laptop GPU, at tens of seconds a question. Qwen 2.5 Coder 14B, exploring with
the tools, came close at a few seconds a question. What made the difference was not size: Qwen 3
reasons before it answers, and the Coder model improved once the server's notes on a result told
it what it had missed. The scores are kept with the collection, not here, since the questions
are about a private collection.

## Privacy

A private collection, or one under rights restrictions such as a national library's, should be
served to a local model. `musiscape-mcp` speaks to any MCP client, and a client in front of an
open model run by Ollama or llama.cpp keeps everything on the machine. A hosted model sees the
schema, the queries and their results, and no audio unless the server was started with
`--audio-root`, which offers the `clip` tool: then a clip the model asks for reaches it.
