<!-- generated from docs/manual/archive/web/texmaker.md by scripts/wiki_sync.py; do not edit here -->

# Texmaker

**Texmaker** is a free, cross-platform [latex](Archive-Linux-Latex) editor.

## Installation

- [Download](http://www.xm1math.net/texmaker/)

### Configuration

#### Guillaume

Here's what I did to add a custom build command that would include the bibtex command: Options --> Configure Texmaker --> Quick Build --> User

```
latex -interaction=nonstopmode %.tex|bibtex %|latex -interaction=nonstopmode %.tex|latex -interaction=nonstopmode %.tex
```

Also, I made sure that the *bibtex' command is defined as follows:*

```
bibtex %
```

## Related links

- [Latex](Archive-Linux-Latex)

## External references

- [Texmaker](http://www.xm1math.net/texmaker/)

