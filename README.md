# rookery-data

Seed data releases for **Belfry**, an Android application for the bell-ringing
community. This repository contains no code; it exists solely to host data
assets attached to GitHub Releases.

## What is published here

Each release carries one or more CBOR files containing tower and ring data
derived from Dove's Guide for Church Bell Ringers. The Belfry application
downloads these assets directly; nothing in this repository is intended for
human consumption.

## Release conventions

- Releases are tagged `belfry-YYYY-MM`, one per monthly data refresh.
- Asset filenames are stable across releases, so a given file can always be
  fetched at:

  `https://github.com/<owner>/belfry-data/releases/download/belfry-YYYY-MM/<filename>.cbor`

- Old releases are never deleted, allowing the application to roll back to a
  previous month's data if required.

## Data source and licence

The data in these assets is derived from
[Dove's Guide for Church Bell Ringers](https://dove.cccbr.org.uk/), published
by the Central Council of Church Bell Ringers (CCCBR).

Dove's Guide data is made available under the
[Creative Commons Attribution-ShareAlike 4.0 licence](https://creativecommons.org/licenses/by-sa/4.0/)
(CC BY-SA 4.0). The derived data published here is made available under the
same licence. Attribution: Dove's Guide for Church Bell Ringers, © CCCBR.

No warranty is given as to the accuracy or completeness of the data.
