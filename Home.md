<!-- generated from docs/manual/README.md by scripts/wiki_sync.py; do not edit here -->

# MOHID documentation

MOHID is a three-dimensional water modelling system developed by MARETEC (Instituto Superior Técnico, University of Lisbon). This folder contains the user and developer documentation, migrated from the old `wiki.mohid.com` MediaWiki and reorganised by topic.

## Start here

- [Overview](Overview) — what MOHID is and how it is built
- [MOHID Water](Water) — the hydrodynamic and water-quality model
- [MOHID Land](Land) — watershed and hydrological modelling
- [Tools](Tools) — pre- and post-processing utilities
- [Input and output](Input-Output) — file formats and keywords

## All sections

| Section | Pages | What it covers |
|---|---|---|
| [Overview](Overview) | 13 | What MOHID is, how it is structured, who develops it and where it is used. |
| [MOHID Water](Water) | 67 | The three-dimensional hydrodynamic and water-quality model for estuaries, coastal seas and reservoirs. |
| [MOHID Land](Land) | 9 | The watershed and hydrological model: runoff, soil water, aquifers and river networks. |
| [MOHID Base](Base) | 11 | The shared libraries every MOHID executable is built on: geometry, grid, files, time and transport. |
| [Tools](Tools) | 64 | Pre- and post-processing programs, graphical interfaces and helper utilities. |
| [Input and output](Input-Output) | 37 | Every input and output file format used by the models, plus the keyword database. |
| [Development](Development) | 60 | How the source code is organised and how to write, compile and debug it. |
| [Building and platforms](Building) | 22 | Compilers, platforms and build recipes for the different systems MOHID runs on. |
| [Tutorials](Tutorials) | 1 | Worked examples and step-by-step guides. |
| [Troubleshooting](Troubleshooting) | 3 | Known problems and how to solve them. |
| [Reference](Reference) | 103 | Glossary, bibliography and the index of every page. |
| [Project](Project) | 9 | Authors, licence, history and how the project is organised. |
| [Archive](Archive) | 189 | Historical material kept for reference only. Not maintained. |

## Other documentation

- [Doxygen API reference](https://github.com/Mohid-Water-Modelling-System/Mohid/blob/master/docs/index.html) — generated from the source code
- [Main repository](https://github.com/Mohid-Water-Modelling-System/Mohid)
- [Migration notes](Migration-Notes) — where this content came from

## Contributing

Pages are plain Markdown: edit them in place and open a pull request against the `docs/manual-migration` branch. Keep one topic per page and link related pages instead of duplicating content.

## Publishing

This folder is the **source of truth**. The GitHub wiki is generated from it by
[`scripts/wiki_sync.py`](https://github.com/Mohid-Water-Modelling-System/Mohid/blob/master/scripts/wiki_sync.py) and the
[`Wiki`](https://github.com/Mohid-Water-Modelling-System/Mohid/blob/master/.github/workflows/wiki-sync.yml) workflow, which flattens the tree
into one wiki page per document and rebuilds `Home`, `_Sidebar` and `_Footer`.

On `master` the workflow publishes to the wiki. On other branches it only builds
the pages and uploads them as the `wiki-pages` artifact, so the result can be
reviewed before merging.

Do not edit the wiki tab directly: the next sync overwrites it. The workflow needs a
`WIKI_TOKEN` secret (a classic personal access token with the `repo` scope), because
the automatic `GITHUB_TOKEN` cannot push to the wiki repository.

