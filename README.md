# charnik-pack-server

A small server that shares your own content packs with other people's
[Charnik](https://github.com/FernDragonborn/charnik), a character tracker for D&D 5e and 5.5e.

**Status: planned. There is no code here yet, and Charnik does not fetch packs from it yet.**

## What it is for

A Charnik content pack is a folder of CSV files. Charnik installs packs from GitHub. This server is for
people who would rather host their packs themselves and do not run a git server: point it at a folder of
packs, and give your friends the address.

## What it will do

- Serve a folder of packs over HTTP, read-only, with one command or a container.
- Work out the list of files and their hashes from the folder itself, so there is no list to maintain.
- Write the same list out once, for a plain static host.

## What it will not do

- No accounts, no database, no uploads.
- No catalogue: a server shares only what its owner put in the folder.
- Nothing installs by itself. Charnik asks before it reaches a server, shows what an update changes, and
  can undo it.

Share content you wrote or have the right to share. What a server carries is its owner's responsibility.

## Licence

MIT, see [LICENSE](LICENSE).
