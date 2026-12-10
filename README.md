# Showtime version list

This repo holds the version data the Showtime launcher downloads. It is generated, so please don't edit it here.

## Files

- `feed.json`: the latest known version of each app, and when it was last checked.
- `catalog.toml`: the list of apps Showtime knows about, with their download pages.

## How it works

Once a day, a job in the Showtime app repo runs Showtime's checker. The checker reads the vendors' own pages and writes `feed.json`. The job then copies `feed.json` and `catalog.toml` here. Showtime downloads both files to show which apps have an update.

## Changing something

Edits belong in the app repo, not here. A change made here is overwritten by the next daily run. To fix how a version is read, edit `feed/vendors.toml` in the app repo. To add or change an app, edit `catalog/catalog.toml` there.
