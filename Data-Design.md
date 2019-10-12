# Naming Convention

The organization of Markdown files and their naming conventions must be established up front and followed explicitly throughout the development process. Here is a proposed naming convention for files and how the folders are organized:

* All file names are lowercase with words separated by underscores.
* Use the first three words of a hymn title.
* Use the first two words of a hymn tune.
* If hymn titles or tunes have the same first words, extend the name by one word until disambiguation is achieved.
* Authors, composers, translators, etc. use the full last name with first name initial.
* If first name begins with the same letter, use full name or add middle initial
* Book sources may use acronyms if easily memorable, or first word or two of the title.

Hymn Examples:	

```
a_mighty_fortress.md
this_is_the_feast.md
this_is_the_threefold.md
```

Tune Examples:

```
bunessan.md
christ_lag.md
es_ist_das.md
es_ist_ein.md
```

Author Examples:

```
gerhardt_p.md	
olearius_j.md
olearius_jg.md
bernard_clairvaux.md
bernard_cluny.md
```

# File Structure

Jekyll establishes `collections` to group discrete kinds of content. The Jekyll configuration file establishes the desired directory for each collection. An underscore `_` must prepend any `collection` directory.

The proposed structure will be as follows

```
_collections
- authors
-- bernard_clairvaux.md
-- bernard_cluny.md
-- gerhardt_p.md	
-- olearius_j.md
-- olearius_jg.md
-- ...
- _hymns
-- a_mighty_fortress.md
-- this_is_the_feast.md
-- this_is_the_threefold.md
-- ...
- _sources
-- ...
- _translators
-- ...
- _tunes
-- bunessan.md
-- christ_lag.md
-- es_ist_das.md
-- es_ist_ein.md
```
