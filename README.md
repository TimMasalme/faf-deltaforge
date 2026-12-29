# faf-deltaforge

Measurement test field and working prototype for a new FAF patching approach.

**Problem.** A FAF version is a small overlay on top of the retail game (Supreme Commander: Forged
Alliance, Steam or GOG). We may not distribute any original game content. Derived files may only be
shipped as patches against content the client already has locally. Players must be able to run old
versions (replays) as well as the current one, and the current version has to stay small to download.

**Approach.** Content-addressed graph. Every file is a node (SHA-256). A target is produced from
sources plus a recipe (`zstd` full file, `zstd-patch` against retail/previous content, `bsdiff` for the
exe, `copy` from retail). The retail files are roots that exist only on the client. The client picks the
cheapest recipe whose sources it holds. The server is plain static files (a directory, any HTTP
server, a CDN or an S3-compatible bucket).

Read first: [`DESIGN-NEXT.md`](DESIGN-NEXT.md) (requirements, findings, decisions, measured results)
and [`ARCHITECTURE.md`](ARCHITECTURE.md) (how the application is built). [`CLAUDE.md`](CLAUDE.md) holds
the project rules and the facts about the input data.

## Background (for readers new to FAF patching)

Terms in *italics* are explained in the [glossary](#glossary) at the end of this file.

**What has to be patched.** FAF (Forged Alliance Forever) is the community-run multiplayer platform
for the 2007 game Supreme Commander: Forged Alliance. FAF does not ship a game of its own: players
install the original game (the *retail* install, from Steam or GOG) and FAF adds to it. A FAF
*version* (a number such as 3840) is a set of files that replace or extend retail files: Lua game
code, textures, models, balance data, and a modified game executable (`ForgedAlliance.exe`). The game
finds its files through a virtual file system built from archives (`.scd`, `.nx2`, `.nxt`, all plain
zip files) that are *mounted* in a fixed order; where two archives contain the same path, the one
mounted first wins. FAF's files therefore work as an *overlay* on top of retail.

Two things make this harder than an ordinary game update:

- **Replays.** A FAF replay only plays back correctly on exactly the version that recorded it, so
  players need access to *old* versions, not just the newest.
- **Copyright.** FAF may not distribute the original game's content. FAF files that were made by
  editing a retail file contain retail content. Such a file may only be delivered as a *patch*
  against a retail file the player already owns, never as a full file.

**How it works today (the legacy system).** The FAF server keeps a version table (`data/` holds an
export): 19 *logical files* (the exe, init and data-path scripts, a DLL, an old `faforever.faf`
archive and eleven mod *parts* such as `lua`, `textures`, `units`) and, for every logical file, one
row per version in which it changed, with the file's name and MD5. FAF version N is, for each
logical file, the row with the highest version <= N. Each part is a zip that holds a **full
snapshot** of that part, not a difference to the previous one, and the client just mounts the zips
of the wanted version. This is simple, but a changed part is a new complete file, and the zips
contain retail-derived files as ordinary content (the compliance measurements found 1,239 distinct
contents at new paths that are really edited retail files). The full history is 2,303 files, 49 GB.

**Why not simply patch from version to version?** The obvious fix is a binary patch (e.g. bsdiff)
from each version to the next, applied to whole archives. The design discussion behind this project
found two problems with that:

1. *Version coupling.* A patch only applies to exactly the version it was made from. When FAF's
   source repository later copies more original files into a version, the assumptions about what a
   base contains break.
2. *IO amplification.* Patching inside nested archives means unpacking them to temporary folders,
   diffing and re-zipping, so every byte is written several times. On slow disks that costs more
   than downloading the file.

**The approach here.** Describe every version as a list of files with content hashes (a *manifest*),
and make every file buildable by several alternative *recipes* (full file, patch against a retail
file, patch against an older FAF file). The player's computer takes the cheapest recipe for which it
holds the inputs. Retail files are the starting points; they exist only on the player's side. This is
a measurement field and prototype: the server side (`publish`) and the downloading side (`install`)
work and are tested, launching the game from the result is not built yet.

## Hard rule

Never distribute copyrighted original content. Patches are generated against local retail files, and
nothing original is uploaded. The one agreed exception is a measured, per-patch leak budget for the
exe *anchors*, the patches that start an exe chain from the retail exe (see DESIGN-NEXT.md 3.12).
Counsel should confirm it before release.

## Build

```
cargo build --release          # binary: target/release/faf-deltaforge
cargo test --release           # unit + end-to-end tests on a synthetic game (see Tests)
```

Needs a current Rust toolchain (tested with cargo 1.99).

**Prebuilt binaries.** `.github/workflows/build.yml` tests and builds Windows (x64, ARM64), Linux (x64,
ARM64; static, any distribution) and macOS (ARM64) on every pull request and push to `main`; the archives
are attached to the workflow run. To release, set the version in `Cargo.toml`, run `cargo check` to
update `Cargo.lock` (the workflow builds with `--locked`), commit both and push the tag `v<version>`: the
same archives plus `SHA256SUMS` go into a draft release, to be checked and published by hand.

**Output.** A command's result (its report) goes to stdout, progress and diagnostics to stderr. The
log level is `info` by default; `-v` adds debug output, `-vv` trace, `-q` shows only warnings, `-qq`
only errors. `FAF_DELTAFORGE_LOG` takes an env_logger filter and overrides the flags, e.g.
`FAF_DELTAFORGE_LOG=gate=debug` lists every recipe the compliance gate drops (very chatty).

## Inputs (all local, none are in the repo)

| Input | Default location |
|---|---|
| Steam retail | `~/.local/share/Steam/steamapps/common/Supreme Commander Forged Alliance` |
| GOG retail | `~/faf/faf-gog` |
| FAF legacy files (2303 files, 49 GB) | `~/faf/legacy-featured-mod-files/updates_faf_files` |
| Version tables | `data/updates_faf.csv`, `data/updates_faf_files.csv` (committed) |
| Retail inventories | `out/steam.jsonl`, `out/gog.jsonl` (committed, made by `scan-retail`) |

Version resolution: FAF version N uses, for each logical file (fileId), the row with the highest
`version` <= N. `.nxt` / `.nx2` files are plain zips with a full snapshot of one mod part.

## The prototype: publish, push, install, verify

### Example: a repository from scratch

Everything below runs from the repository root. Defaults point at the paths in the inputs table; on
another machine set the three environment variables (or pass `--dir`, `--baseline`, `--roots`).

```sh
cargo build --release
export PATH="$PWD/target/release:$PATH"
STEAM="$HOME/.local/share/Steam/steamapps/common/Supreme Commander Forged Alliance"
GOG="$HOME/faf/faf-gog"
export FAF_DELTAFORGE_LEGACY_DIR="$HOME/faf/legacy-featured-mod-files/updates_faf_files"
export FAF_DELTAFORGE_BASELINES=out/steam.jsonl,out/gog.jsonl   # same order as FAF_DELTAFORGE_ROOTS
export FAF_DELTAFORGE_ROOTS="$STEAM,$GOG"

# 1. Inventories of the retail editions the repository supports (committed in out/; redo if they
#    change or you add an edition). About 2 s each.
faf-deltaforge scan-retail "$STEAM" -o out/steam.jsonl
faf-deltaforge scan-retail "$GOG" -o out/gog.jsonl

# 2. Check the legacy files against the MD5s in the version table (reads all 49 GB; the 3832 lesson:
#    the tables themselves can be wrong, see DESIGN-NEXT.md 3.13)
faf-deltaforge scan-faf

# 3. Find retail content inside FAF files: writes out/derived_sources.csv, which publish uses as
#    extra patch sources. Without it publish uses same-path sources only and more recipes fail the gate.
faf-deltaforge compliance

# 4. Keys, once. The root key signs only keys.json: keep root.key offline. Release keys sign the
#    channel indexes and live with the publisher; a CI key may be limited to develop.
faf-deltaforge keygen --out keys/root          # writes keys/root.key + keys/root.pub
faf-deltaforge keygen --out keys/release
faf-deltaforge keygen --out keys/ci
faf-deltaforge delegate --root-key keys/root.key --out work/repo/keys.json \
    --release-pub keys/release.pub --release-pub keys/ci.pub=develop

# 5. Publish into the stable channel (the default). One run with all versions: the exe chain then
#    has a single retail anchor. 197 versions with rows, 3608..3840:
VERSIONS=$(cut -d, -f3 data/updates_faf_files.csv | awk '$1 >= 3608' | sort -nu | paste -sd,)
faf-deltaforge publish --repo work/repo --versions "$VERSIONS" --sign-key keys/release.key \
    --max-leak 131072 --leak-report out/leak_gate.csv
#    Fails if the compliance gate leaves an edition without a usable recipe; the report names them.

# 6. Optional: upload to an S3-compatible bucket (blobs first, channel indexes last; never deletes)
export AWS_ACCESS_KEY_ID=...  AWS_SECRET_ACCESS_KEY=...
faf-deltaforge push --from work/repo --to s3://bucket/faf --s3-endpoint https://s3.example.org
#    ... or serve the directory over HTTP for a test:
python3 -m http.server -d work/repo 8080 &

# 7. Client: install a version against a local retail install. --repo is a directory, an
#    http(s) URL or s3://bucket/prefix; only keys/root.pub has to ship with the client.
#    --channel defaults to stable, --version to the channel's newest.
faf-deltaforge install --repo http://localhost:8080 --pubkey keys/root.pub \
    --retail "$STEAM" --work work/client-steam --version 3840
#    -> work/client-steam/trees/stable/3840/ (overlay files) + mounts.json (what to mount, in order)
faf-deltaforge install --repo http://localhost:8080 --pubkey keys/root.pub \
    --retail "$STEAM" --work work/client-steam --version 3838   # a replay: reuses the store, downloads only what differs

# 8. Development check: the installed tree equals the files the engine sees with the legacy zips
faf-deltaforge verify --retail "$STEAM" --work work/client-steam --version 3840
```

**Later releases.** Publish into the same `--repo` with the full version list plus the new versions:
publishing is deterministic, existing blobs are not rewritten, unchanged manifests keep their packed
and delta blobs, and the index sequence increases. A run with only the new version would give its exe
a fresh retail anchor instead of a patch from the previous build. Re-sign at least every
`--index-valid-days` (default 30) by publishing again, or clients refuse the expired index.
Then `push` again. A new release key only needs a new `delegate` with the root key; `delegate`
writes the complete list, so name every key that should keep signing.

**A develop channel.** Snapshots are builds with increasing numbers in their own channel; the
newest N stay, older ones are dropped from the index and later garbage-collected. Blobs are shared
with stable, so content both channels have is stored and downloaded once.

```sh
# each CI run: the retained window of builds in one run (until the release importer exists)
faf-deltaforge publish --repo work/repo --channel develop --keep 10 --versions "$WINDOW" \
    --sign-key keys/ci.key --index-valid-days 7
faf-deltaforge push --from work/repo --to s3://bucket/faf --s3-endpoint https://s3.example.org

# garbage collection, in the same job (never concurrently with publish or push)
faf-deltaforge gc --repo s3://bucket/faf --s3-endpoint https://s3.example.org            # dry run
faf-deltaforge gc --repo s3://bucket/faf --s3-endpoint https://s3.example.org --delete   # after 24 h grace
faf-deltaforge gc --repo work/repo --delete                                               # publisher copy too

# player
faf-deltaforge install --repo https://cdn.example/faf --pubkey keys/root.pub --retail "$STEAM" \
    --work work/client-steam --channel develop
```

`gc` deletes an object only after it has been unreferenced for `--grace-hours` (default 24, so
clients that fetched an older index can finish), refuses to delete anything if an index or listed
manifest cannot be read, and never touches keys outside `blobs/` and `channels/`. `gc --check` fails
if a referenced object is missing or has a wrong size (it compares sizes, not contents). Stable
produces garbage only after republishing with other settings, an input fix or an aborted push.

`scripts/e2e-real.sh` runs steps 4, 5, 7 and 8 for a few versions on both editions.

## Configuration

A player should not retype the retail path, repository and key on every run. `install` and `verify`
read their defaults from a TOML file (`faf-deltaforge config path` prints where: `~/.config/faf-deltaforge/config.toml`
on Linux, `%APPDATA%\faf-deltaforge\config.toml` on Windows; `--config FILE` or `$FAF_DELTAFORGE_CONFIG` pick another).

Easiest first step: `faf-deltaforge init` is an interactive questionnaire. It asks for the retail install
(pre-filled when it finds a Steam or GOG install in a usual place), the repository and the root public key,
then for the optional settings (work directory, channel, cache limit, versions to keep, and the S3 endpoint and
region if the repository is `s3://`), each with its default in brackets: Enter accepts it. A default you accept
is not written to the file, so it keeps following future changes of the built-in default. Existing settings
are offered as the defaults, so running it again to change something is safe. Answers can also be given as
flags (`init --retail DIR --repo URL --pubkey KEY --work DIR`); without a terminal that is the only way, and
the three required values must then be given or already be in the file. Single values are changed with
`config set`:

```sh
faf-deltaforge config set retail "$HOME/.local/share/Steam/steamapps/common/Supreme Commander Forged Alliance"
faf-deltaforge config set repo https://cdn.example/faf
faf-deltaforge config set pubkey /path/to/root.pub       # hex or a key file; validated when set
faf-deltaforge install                                   # newest version of the stable channel
faf-deltaforge config show                               # what is set (and where)
faf-deltaforge config unset retail
```

Keys: `repo`, `pubkey`, `retail`, `work` (default: the platform data directory, `~/.local/share/faf-deltaforge`),
`channel`, `cache_mb`, `keep_trees`, `s3_endpoint`, `s3_region`. Precedence per setting: **flag >
environment variable (`FAF_DELTAFORGE_REPO`, `_PUBKEY`, `_RETAIL`, `_WORK`, `_CHANNEL`) > config file >
built-in default.** The file is checked strictly (an unknown key is an error, not ignored), `config set`
validates values and stores paths absolute; in a hand-edited file relative paths are relative to the
file. `--insecure` is deliberately not configurable. The publisher commands (`publish`, `push`, `gc`)
do not read the file.

How it works (repository format, publish stages, compliance gate, install, client cache, trust model,
invariants): [`ARCHITECTURE.md`](ARCHITECTURE.md). Measured results: [`DESIGN-NEXT.md`](DESIGN-NEXT.md) 3.13.

**Options worth knowing** (`--help` lists all):

- `publish`: `--max-leak` / `--max-leak-exe` are the compliance budgets per recipe (default 64 KiB for
  overlay files, 1 MiB for exe anchors; placeholders until counsel sets them; the real history needs
  `--max-leak 131072`). `--allow-leak-violations` publishes anyway and reports, `--leak-report` names the
  CSV, `--exe-anchor-every N` adds periodic retail anchors to the exe chain. The index expires after
  `--index-valid-days` (default 30); publish again to re-sign. Without `--sign-key` the index is
  unsigned and clients need `--insecure`.
- `publish`: `--channel` (default `stable`) and `--keep N` (retention, default 0 = keep all). A
  directory with the layout from before channels (`index.json` at the top) is refused: publish into a
  new one. Manifests a channel already has are never changed unless `--rewrite` is given.
- `--release <version>=<dir|zip>[:<exe>]` (repeatable, `publish` and `verify`): a version from an fa
  repo tree instead of the legacy files, e.g. `git -C ../fa archive --format=zip -o $PWD/work/fa-3719.zip 3719`
  and `--release 3719=work/fa-3719.zip`. Prefer zips: they are read in place, while an unpacked tree
  costs thousands of files (inodes) per version. Folders become parts as in the deployment; missing
  folders and a missing exe keep the previous version's.
- `install`: `--pubkey <root public key>` is required (or `--insecure` for development).
  `--channel` (default `stable`), `--version` (default: the channel's newest). `--cache-mb` limits the
  content store (default 3072, 0 = unlimited), `--keep-trees` the number of version trees kept per
  channel (default 3); `--rescan` re-indexes the whole retail install and accepts
  retail archives whose content changed.
- Persisted settings: `faf-deltaforge config set|unset|show|path` (see "Configuration" below).
- `delegate`: `--release-pub <key>[=<channel>,...]`, repeatable; without channels a key may sign all.
- `<repo>` is a directory, `http(s)://host/base` or `s3://bucket/prefix`. For S3 give `--s3-endpoint`
  (or `$AWS_ENDPOINT_URL`) and optionally `--s3-region` (or `$AWS_REGION`); URLs are path-style
  (MinIO, R2, Ceph). Requests are signed with AWS Signature V4 if `AWS_ACCESS_KEY_ID` /
  `AWS_SECRET_ACCESS_KEY` (and optionally `AWS_SESSION_TOKEN`) are set, otherwise anonymous.
- `verify` needs the legacy files: a development check, not for players (`--channel`, default `stable`).
- `gc`: `--repo` (directory or `s3://`), `--delete`, `--grace-hours`, `--check`.

## Measurement commands

All of these read the inputs above and write reports and CSVs into `out/` (committed, so the numbers
in DESIGN-NEXT.md can be traced). Defaults for the shared options (`--dir`, `--files-csv`,
`--logical-csv`, `--baseline`, `--roots`, `-o/--out`) match the table of inputs. `--help` lists all.

| Command | Purpose |
|---|---|
| `scan-retail <root> -o f.jsonl` | Phase 1: inventory of every loose file and every `.scd`/zip entry (SHA-256), about 2 s |
| `diff-retail a b [--limit]` | Phase 1: compare two inventories by content hash (Steam vs GOG: only 7 differ) |
| `scan-faf [--skip-md5]` | Phase 2: resolve manifests for all versions 1..3840, classify entries vs retail, overlay sizes, change frequency |
| `compliance [--mdiv --min-cover --min-windows]` | Find retail content inside FAF files (rolling hash), write `derived_sources.csv` |
| `final-check [--mdiv]` | Residual leak against the final dictionaries (lower bound, not exact literals) |
| `simulate [--level]` | zstd patch-from sizes per content and download scenarios |
| `keyframes [--level]` | Keyframe policies, forward and reverse chains: storage vs download |
| `build-manifests` | Overlay-only manifests per version with full and delta zstd sizes |
| `edition-diff` | Patches against the GOG baseline vs the Steam baseline |
| `mount-check` | Engine mount order (first mounted wins, whitelists) vs the highest-fileId rule |
| `hiding` | Retail entries lost because their archive is no longer mounted |
| `exe [--level --mdiv]` | FAF exe builds vs retail exe and vs the previous build (zstd, bsdiff, leaks) |
| `exe-leak [--mdiv]` | Where the leaked exe bytes come from (client's other files, other edition) |

Typical order to reproduce from scratch: `scan-retail` for both editions, `scan-faf`, `compliance`,
then the rest. `compliance` must run before the commands that read `out/derived_sources.csv`.

## Source layout and tests

Code map and test levels: [`ARCHITECTURE.md`](ARCHITECTURE.md) sections 9 and 10.

```
cargo test --release                      # unit + end-to-end tests on a synthetic game, a few seconds
cargo llvm-cov --release --summary-only   # line coverage (about 90 %); --html for a browsable report
scripts/e2e-real.sh                       # publish, install, verify on the real inputs (VERSIONS=..., FRESH=1)
scripts/fa-repo-test.sh                   # stable from fa tags, develop CI rounds with retention + gc (FA=../fa)
```

## Glossary

| Term | Meaning |
|---|---|
| **FAF** | Forged Alliance Forever, the community multiplayer platform; also the name of the mod (the "featured mod") it distributes. |
| **fa repo** | FAF's public git repository with the game's Lua code and assets (`~/faf/fa` locally). Its release tags are numbered like versions. The *shipped* files, not git, are the source of truth (DESIGN-NEXT.md 3.14). |
| **retail, edition** | The original game as the player bought it. An edition is one distribution of it (Steam, GOG; retail CD is not covered yet). Editions are almost identical; the exe differs. |
| **`.scd`, `.nx2`, `.nxt`** | Zip archives the game mounts. `.scd` are retail's; `.nx2` / `.nxt` are FAF's (`.nxt` is the older name). |
| **part** | One mod archive of a FAF version (`lua`, `textures`, `units`, ...), a full snapshot of that folder of the fa repo. |
| **logical file** | One row of `data/updates_faf.csv`: a part, the exe or another file, tracked across versions. |
| **version, build** | A FAF version is a number (3840). In the `develop` channel every snapshot is a *build* with its own increasing number. |
| **legacy files** | The 2,303 files the existing deployment wrote for all versions, plus the version tables. Input of `publish`. |
| **mount, mount order** | Registering an archive or folder in the game's virtual file system. For a path in several mounted places the first mounted wins. |
| **overlay** | The files of a version that the retail archives it still mounts do not already provide with the same content. Only these have to be obtained. |
| **content, node** | A file's bytes, identified by the SHA-256 of the uncompressed data. Identical bytes at any path or version are one node. |
| **manifest** | The description of one version: path, content hash, size and recipes of every overlay file, plus the retail archives to keep mounted. |
| **recipe** | One way to build a node: `copy` from a local file, `zstd` (a compressed full file, only for FAF-authored content), `zstd-patch` (a patch against one or more source contents) or `bsdiff` (used for the exe). |
| **patch** | Data that turns known source bytes into the target. Needs the sources; contains only what differs. `zstd` "patch-from" uses the source as a dictionary; `bsdiff` is a classic binary diff. |
| **root** | Content that exists only on the client (retail files). Never uploaded; every recipe chain must end in roots or in content the client already built. |
| **anchor, chain, hop** | The exe is patched from the retail exe once (the anchor) and every later build from the previous one (a chain of hops), so only the first build needs retail bytes. |
| **compliance gate, leak** | At publish time the gate measures how many retail bytes a patch would have to carry itself (its *leak*) and rejects patches over a budget. |
| **channel** | A named line of versions with its own signed index: `stable` (numbered releases, all kept) and `develop` (snapshots of FAF's `fafdevelop` branch, only the newest N kept). |
| **repository** | The static files the publisher produces: `keys.json`, channel indexes, manifests and blobs (ARCHITECTURE.md section 4). |
| **blob** | A file in the repository's `blobs/` folder, named by its SHA-256: a recipe payload, a packed manifest or a manifest delta. |
| **store, tree** | On the player's side: the *store* holds every built content once; a *tree* is one version's overlay as links into the store, so switching versions copies nothing. |
| **publisher, `gc`** | The server-side job that runs `publish`; `gc` deletes blobs no channel references any more. |
| **root key, release key** | Ed25519 keys. The offline root key signs the list of release keys; a release key signs a channel's index. The client ships with the root public key. |
| **replay** | A recording of a match that only plays back on the exact FAF version that made it. |
