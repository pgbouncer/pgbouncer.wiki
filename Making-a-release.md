# Making a release

## Preparation

- Check out the `pgbouncer` and `pgbouncer.github.io` repositories next to each other.
- Make sure that you can build both pgbouncer and the web site locally.
- Check that Travis CI is building successfully. [![Build Status](https://travis-ci.org/pgbouncer/pgbouncer.svg?branch=master)](https://travis-ci.org/pgbouncer/pgbouncer)

## Code changes

- Update libusual if changes are pending.
- Update the following files with new version number and date:
    - `NEWS.rst`
    - version number in `configure.ac`
    - `debian/changelog`
    - `doc/frag-*`
- `git commit -m 'vX.Y.Z'`
- `git tag pgbouncer_X_Y_Z`
- Build the release tarball: `git clean -fdx; ./autogen.sh; ./configure; make dist`

## Update the web site

- Copy release tarball into a new directory under `downloads/`.  (We don't use the GitHub releases feature at this point.  The canonical location for the release tarball is in the web site repository.)
- `make doc` (This updates `_data/downloads.json`, `changelog.md`, and other files, and copies over documentation files from the `pgbouncer` repository.)
- Write a release post in `_posts`.
- `git commit -a -m 'vX.Y.Z'` (no tag)

When satisfied, push all the changes in both repositories.

## Announcements

- [Gitter](https://gitter.im/pgbouncer/pgbouncer)
- pgsql-announce
- PostgreSQL web site [news](https://www.postgresql.org/account/news/new/)
- (optionally, tweet from personal account)