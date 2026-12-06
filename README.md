# qBittorrent: an empty torrents.db stops every start, and BT_backup is never imported

This repository reproduces a problem in [qBittorrent](https://github.com/qbittorrent/qBittorrent)'s SQLite resume data storage,
for a report on that project's issue tracker.

The storage decides between creating the database and upgrading it by whether `torrents.db` exists:
[`needCreateDB = !dbPath.exists()`][need].
A 0-byte file exists,
so qBittorrent takes the upgrade path,
reads the empty database as schema version 1 because it has no `download_path` column ([constructor][ctor]),
and the first upgrade step alters a `torrents` table that is not there ([upgrade][upd]).
The start ends with "no such table: torrents Unable to execute statement",
and the file stays empty,
so every later start ends the same way.
The same existence test decides whether session start imports `BT_backup` into the database
([session setup][ses]),
so with an empty file present the import is skipped too,
and a start with "Fastresume files" selected fails the same way,
because it opens the file to import from it.

A failed first creation leaves such a file:
SQLite creates it before it takes its first lock,
so a failure before the first write (here,
a security profile that refused the lock) leaves 0 bytes behind,
and a failure after the switch to WAL mode but before the tables are committed
leaves a page that holds only that setting.

## Expected result

- ❌ The stock job fails (red): Arch's qBittorrent 5.3.1 and `master` both stop on an empty `torrents.db` and skip the import, which reproduces the problem.
- ✅ The patched job passes (green): the patch creates the schema whenever the `torrents` table is missing, and imports `BT_backup` whenever it did.

GitHub shows the stock job with a red cross and the other with a green check,
so a run whose overall status is "failure" is the expected outcome.

## Steps both jobs share

Both jobs run in a `cachyos/cachyos` container,
install the Arch packages (Qt 6.12,
libtorrent-rasterbar 2.1,
SQLite 3.54),
and build `qbittorrent-nox` from `master` at [`8791497b4d`][commit].
The stock job also checks that the packaged binary reports 5.3.1.
Each binary then runs six scenarios,
each for 12 seconds,
in a fresh home folder,
with SQLite selected unless the scenario says otherwise:

- `missing-db` (control): no `torrents.db`; the database is created.
- `empty-db`: a 0-byte `torrents.db`.
- `wal-only-db`: a `torrents.db` made by `sqlite3 torrents.db 'PRAGMA journal_mode=WAL;'`, one page and no tables.
- `legacy-empty-db`: "Fastresume files" selected and a 0-byte `torrents.db`.
- `import-missing-db` (control): a run with "Fastresume files" adds a generated torrent, so `BT_backup` holds it; the next run, with SQLite and no `torrents.db`, imports it.
- `import-empty-db`: the same, with a 0-byte `torrents.db` before the SQLite run.

`exit=124` means the program was still running when the 12 seconds ran out;
`exit=1` means it stopped on the error.

## ❌ Stock: fails (red)

The job `stock qBittorrent (a red run means the bug reproduced)` runs the scenarios with Arch's `qbittorrent-nox` 5.3.1 and `master`.
Its control steps pass,
and its steps that expect an empty or WAL-only `torrents.db` to be handled fail.

## ✅ Patched: passes (green)

The job `qBittorrent master with the patch`
applies [`resume-database-is-created-when-its-schema-is-missing.patch`](resume-database-is-created-when-its-schema-is-missing.patch) first.
The storage constructor creates the schema when the `torrents` table is missing,
whatever the file holds,
and reports that through `isNewlyCreated()`;
session setup imports `BT_backup` when it did.

[need]: https://github.com/qbittorrent/qBittorrent/blob/8791497b4d60b705838c8c3dfc696a6ce0768dcf/src/base/bittorrent/dbresumedatastorage.cpp#L261
[ctor]: https://github.com/qbittorrent/qBittorrent/blob/8791497b4d60b705838c8c3dfc696a6ce0768dcf/src/base/bittorrent/dbresumedatastorage.cpp#L261-L276
[upd]: https://github.com/qbittorrent/qBittorrent/blob/8791497b4d60b705838c8c3dfc696a6ce0768dcf/src/base/bittorrent/dbresumedatastorage.cpp#L511-L539
[ses]: https://github.com/qbittorrent/qBittorrent/blob/8791497b4d60b705838c8c3dfc696a6ce0768dcf/src/base/bittorrent/sessionimpl.cpp#L1478-L1490
[commit]: https://github.com/qbittorrent/qBittorrent/commit/8791497b4d60b705838c8c3dfc696a6ce0768dcf
