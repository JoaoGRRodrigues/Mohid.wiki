<!-- generated from docs/manual/io/keywords/blocks.md by scripts/wiki_sync.py; do not edit here -->

# Blocks

## Overview

Another way of defining options in a MOHID input data file is, as referred above, by using information blocks. These blocks are normally used so that advanced options can be defined through the combination of groups of keywords.

## Block definition

![](images/Block1.jpg)

**Structure of a block**

Each block of information is delimited by a ***begin block tag*** and an ***end block tag***, each written in a different line. The ***begin block*** and ***end block*** tags are normally written between the following symbols **<** and **\>** (e.g. <beginproperty> and “<endproperty>”).

## Reading procedure

![](images/Block2.jpg)

**Reading procedure of a block**

The reading procedure is similar to the [keywords](Input-Output-Keywords-Keywords), but this time the 2 tags must be successfully found in order to define a block, identifying the line numbers where the block begins and ends. This allows a regular [keyword](Input-Output-Keywords-Keywords) search algorithm to work only between the 2 tags. A block can also be defined inside another block, therefore creating a hierarchical structure, in where up to three levels are allowed.

## Related links

- [MOHID keyword Database](Input-Output-Keywords-Keyword-list)
- [Keywords](Input-Output-Keywords-Keywords)
- [New\_Keyword](Input-Output-Keywords-New-keyword)
- [Module EnterData](Base-Module-enterdata)

