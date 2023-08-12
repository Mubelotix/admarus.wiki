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

## Publishing

### Basics

### Complete Websites

### Exotic data