# Rookery Data

Seed data releases for **Belfry**, an Android application for the
bell-ringing community. This repository contains no code; it exists
solely to host data assets attached to GitHub Releases.

## What is published here

Each release carries eight assets: `manifest.json`, which describes
the release contents, six CBOR files — `tower.cbor`, `ring.cbor`,
`bell.cbor`, `frame.cbor`, `founder.cbor`, `change.cbor` — containing
tower, ring, bell, frame, founder, and change data derived from Dove's
Guide for Church Bell Ringers, and `atlas-markers.cborgz`, a
gzip-compressed CBOR file of tower map markers. The Belfry application
downloads these assets directly and verifies them against the manifest;
nothing in this repository is intended for human consumption.

## Release conventions

- Releases are tagged `belfry-YYYY-MM`, one per monthly data refresh.
- Asset filenames are stable across releases, so any file for any
  month can always be fetched at:

  `https://github.com/tower-guidev2/rookery-data/releases/download/belfry-YYYY-MM/<filename>`

- GitHub's "Latest" mark does not select the release in use; the
  Belfry application's own configuration does.
- Old releases are never deleted, allowing the application to roll
  back to a previous month's data if required.

## Data source and licence

The data in these assets is derived from
[Dove's Guide for Church Bell Ringers](https://dove.cccbr.org.uk/),
published by the Central Council of Church Bell Ringers (CCCBR).

Dove's Guide data is made available under the
[Creative Commons Attribution-ShareAlike 4.0 licence](https://creativecommons.org/licenses/by-sa/4.0/)
(CC BY-SA 4.0). The derived data published here is made available under
the same licence. Attribution: Dove's Guide for Church Bell Ringers,
© CCCBR.

No warranty is given as to the accuracy or completeness of the data.
