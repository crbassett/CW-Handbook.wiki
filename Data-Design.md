# Naming Convention

The organization of Markdown files and their naming conventions must be established up front and followed explicitly throughout the development process. Here is a proposed naming convention for files and how the folders are organized:

* All file names are lowercase with words separated by underscores.
* Use the first three words of a hymn title.
* Use the first two words of a hymn tune.
* If hymn titles or tunes have the same first words, extend the name by one word until disambiguation is achieved.
* Authors, composers, translators, etc. use the full last name with first name initial.
* If first name begins with the same letter, use full name or add middle initial
* Book sources may use acronyms if easily memorable, or first word or two of the title.

**Hymn File Examples:**

```
a_mighty_fortress.md
this_is_the_feast.md
this_is_the_threefold.md
```

**Tune Examples:**

```
bunessan.md
christ_lag.md
es_ist_das.md
es_ist_ein.md
```

**Author Examples:**

```
gerhardt_p.md	
olearius_j.md
olearius_jg.md
bernard_clairvaux.md
bernard_cluny.md
```

# File Structure

Jekyll establishes `collections` to group discrete kinds of content. The Jekyll configuration file establishes the desired directory for each collection. An underscore `_` must prepend any `collection` directory.

The proposed structure will be as follows:

```
collections
-- _persons
---- bernard_clairvaux.md
---- bernard_cluny.md
---- gerhardt_p.md	
---- olearius_j.md
---- olearius_jg.md
-- _texts
---- a_mighty_fortress.md
---- this_is_the_feast.md
---- this_is_the_threefold.md
-- _tunes
---- bunessan.md
---- christ_lag.md
---- es_ist_das.md
---- es_ist_ein.md
-- _sources
---- ecl.md
---- cw.md
```

# YAML Front Matter

Jekyll uses a markup style called YAML for front matter. Jekyll reads the YAML front matter of each file and uses the data to build the finished website. One may think of the YAML front matter as roughly equivalent to fields in a database-driven website.

The proposed YAML front matter keys are below.

**Handbook Data**

```
title: The published, English name of the hymn
original: The name of the hymn in its original language
alternate: Alternate name(s) of the hymn
section: The section in the pew edition where the hymn is located
number: The hymn's number in the published pew edition
text_author: Original author of the hymn text (use machine-readable key)
text_translator: Translator of the hymn (use machine-readable key)
text_source: Book or general source of a hymn (use machine-readable key)
tune_name: Tune name associated with the hymn (use machine-readable key)
tune_composer: Composer of the hymn tune (use machine-readable key)
tune_source: Source of the hymn tune (use machine-readable key)
setting_composer: Composer of musical setting of tune (use machine-readable key)
setting_source:: Source of musical setting of tune (use machine-readable key_
scripture: Scripture associated with the hymn. Uses array or string.
bible_names: Used in CW93 Handbook. Comma-separated values?
topics:	Comma-separated values
```

**Development Data**

```
layout: Jekyll layout (set default in `config.yml`)
date: date last changed, update manually
workflow: choose from a pre-defined list of workflow states
devnote: Single string of development notes, used as needed
```