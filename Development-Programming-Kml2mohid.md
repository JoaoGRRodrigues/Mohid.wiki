<!-- generated from docs/manual/development/programming/kml2mohid.md by scripts/wiki_sync.py; do not edit here -->

# Kml2Mohid

**Kml2Mohid** is a little program that converts [Google Earth](Archive-Web-Google-earth) [kml](Archive-Linux-Kml) files into Mohid GIS data files. It's quite useful to quickly create coastlines in [Google Earth](Archive-Web-Google-earth).

## Syntax

Open a command-line window and type:

```
> kml2mohid.exe MyGEDataFile.kml
```

It may output a point file (.xyz), a line file (.lin) and/or a polygon file (.xy) depending if it finds relevant data in the [kml](Archive-Linux-Kml) file.

## Other platforms

Alternatively, you may install [ruby](Archive-Linux-Ruby) and use the ruby [source code](http://www.mohid.com/hydrogroup/data_sources/kml2mohid.zip) (~80 lines). Eventually one may create a local executable with the [rubyscript2exe](Archive-Linux-Ruby) module.

```
> ruby kml2mohid.rb MyGEDataFile.kml
```

