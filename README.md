# Chess player names

A list of chess players in one compact file: for each person the spelling of the
name, other and former names, FIDE id, title, federation, dates of birth and
death, peak rating and rating history. A program can use it to give a player one
spelling across many games.

| | |
|---|---|
| Issue | October 2026 |
| File | `player-list-2026-10.bin` (34,828,319 bytes) |
| People | 596,899, of whom 586,072 have a FIDE id |
| Other names | 46,675 |

`manifest.json` gives the current file's name, size and SHA-256.

## Source

The list is converted from the player data file of
[Scid](https://scid.sourceforge.net/), `ratings1026.zip`, published at
<https://sourceforge.net/projects/scid/files/Player%20Data/>
(SHA-256 `9cf0bee0bfbc7fe481d9a469feb9d1392740726dde13890180b6b1d8757f4196`).

    Spellcheck file for Scid with the FIDE ratings Oct-2026

    Copyright (C) 2001-2015.
    Franz Nagl
    Heinz van Saanen

    Copyright (C) 2018-2026
    Uwe Klimmek

All credit for the data goes to them.

## What the conversion changed (December 2026)

- The marks that tell namesakes apart (`Kovac, Darko2`) are cut from 12,337 names.
- "Dr" and "Prof" are cut from 2,059 names (`Abele, Klaus, Dr.` is
  `Abele, Klaus`); the name with the title stays as an other name.
- Apostrophes, spaces, commas and letter case are made uniform
  (`AARAB,ILIAS` is `Aarab, Ilias`).
- A FIDE id that stands on several people (8 ids) is taken off all of them.
- One entry that cannot be read as a name is left out.
- Rating lines that cannot be read, or that do not have as many values as FIDE
  published lists that year, are left out (24 lines and 24,069 years of a person).

## The file

Little-endian. The 8 bytes `PLRLIST1`, a `u32` header length, a JSON header
(issue, counts, source, notice, the calendar of rating periods, the lengths of
the two sections), then two zstd frames:

1. People: UTF-8 text, one person a line, fields separated by tabs: spelling,
   FIDE id, title, federation, born, died, peak rating, other names joined by `|`.
2. Ratings: for each person with a history a `u32` line number (from 0), a `u16`
   number of runs, then runs of `u16` first period (its place in the calendar),
   `u16` number of periods and `u16` rating.

## Licence

GNU General Public License, version 2 or (at your option) any later version, as
the source file. See `LICENSE`. There is no warranty.
