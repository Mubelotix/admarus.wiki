# Getting started

This page will guide you through using Admarus once you have it installed and running. See [the installation page](installation) if needed. 

### Table of Contents

* [Searching](#searching)
  - [Basics](#basics)
  - [Operators](#operators)
  - [Filters](#filters)
* [Publishing](#publishing)
  - [Pages](#pages)
  - [Complete Websites](#complete-websites)
  - [Exotic Data](#exotic-data)
  - [Performance](#performance)

## Searching

### Basics

Admarus works well for latin languages.
As of today, only english is officially supported.
All words with more than 3 letters are indexed.
Casing has no effect on search.
Automatic search of plurals will be supported soon.

### Operators

Admarus supports `AND`, `OR` and `NOT` operators. Operators must be uppercase or they will be considered as words.

`OR` is the default operator, used when none is specified.

```
bitcoin OR filecoin
bitcoin filecoin

harry AND potter

bitcoin AND NOT(crypto)
```

These operators have shorthand signs: `+` or `&` for `AND`, `/` or `|` for `OR`, and `!` for `NOT`.

```
bitcoin / filecoin
bitcoin | filecoin
bitcoin filecoin

Harry + Potter
Harry & Potter

Bitcoin & !crypto
```

Brackets can be used to group complex expressions.

```
bitcoin OR (hedera AND hashgraph)

(harry AND potter) OR (mad AND max)

bitcoin AND (NOT(crypto) OR king)
```

There is another uncommon operator, called `NAmong`, matching a document when at least `n` of the `k` inner expressions match.

```
2(harry, potter, gryffindor)

2(harry, potter)
harry AND potter

1(harry, potter)
harry OR potter
harry potter
```

### Filters

Admarus supports some key-value selectors.

#### Language

The `lang` filter allows selecting the language of documents.
Casing of values is ignored.

```
bitcoin + lang=en

bitcoin + NOT(lang=zh)

bitcoin + (lang=en / lang=fr)
```

This mechanism was found to be insufficient as autocompletion in many code editors add the english language by default.
As a result, many documents in different languages are still marked as english.
That's why Admarus also implements automatic detection of the language (but only english is supported yet).
The filter is still useful as it allows the query to be routed much more efficiently.

#### Rich Content

*Warning: this section is about a feature that's currently being implemented*

Admarus supports schema.org structured data. Documents containing specific objects can be queried using the `schema` filter.

```
cat + schema=ImageObject

harry + potter + schema=VideoObject

pizza + schema=Recipe

1984 + schema=Book

leonardo + vinci + schema=Person

5(never, gonna, give, down, rules) + schema=MusicRecording
```

Documents can match multiple values for a single key.

```
fireworks + schema=ImageObject + schema=VideoObject
```

Note that Admarus automatically converts raw `img`, `video`, `picture` and `audio` html elements into the corresponding schema.org types in order to improve compatibility.

## Publishing

### Pages

The Admarus daemon automatically indexes all pages pinned on your IPFS node.

However, these pages can only be addressed by their cid using `ipfs`.
Standalone pages are usually not ranked very well.

### Complete Websites

Instead of standalone pages, Admarus allows adding whole websites.
The daemon has the ability to keep track of DNS records for your domains and pin their data as they change.

The main benefit is that Admarus will know which page belongs to which domain. It will thus be able to format `ipns` urls from their domain names.
This results in clearer search results and ranking benefits.

Use the argument `dns-pins` when launching the daemon to ask Admarus to pin a domain.

```bash
# Example for ipfs.tech
admarusd --dns-pins=ipfs.tech
```

You can also restrict the pin to a folder scope.

```bash
# Example to pin wikipedia articles only
admarusd --dns-pins=en.wikipedia-on-ipfs.org/wiki
```

There is no limit to how many domains you can pin.

### Exotic data

Admarus is a search engine for the web. Only pages are indexed. Media content is not found directly, but from the pages embedding them.

Only HTML pages are currently supported, but support for MarkDown and PDF will be added in the future.

Any other container data needs to be transcribed to a supported format in order to be indexed.

### Performance

Indexing takes place when you start the Admarus daemon.
It will load all your pinned documents one by one, and store an index in RAM.
The indexing process is slow and ressource-intensive.
This is not a problem for regular users, indexing under a thousand documents.
However, it must be considered if you are willing to contribute more to the network.

An on-disk index can be enabled, allowing Admarus to recover previously indexed documents when started.
It is much more efficient, requiring only 5kB of RAM per document.
To use this feature, please [compile the daemon](building-from-source) with the `database-lmdb` feature.
