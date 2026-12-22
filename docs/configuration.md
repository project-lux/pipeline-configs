# The LUX pipeline configuration

This repository is the live configuration of the LUX data pipeline
([project-lux/data-pipeline](https://github.com/project-lux/data-pipeline)).
This document explains how the pipeline reads it, what every kind of
record is for, every key each kind takes and what it means, and how to
change the configuration safely.

The pipeline's own documentation goes deeper on some topics; this
document links to it where it does:
[cli.md](https://github.com/project-lux/data-pipeline/blob/main/docs/cli.md) (the `lux` commands),
[artifacts.md](https://github.com/project-lux/data-pipeline/blob/main/docs/artifacts.md) (artifacts, compiled stores, rules),
[loader-dsl.md](https://github.com/project-lux/data-pipeline/blob/main/docs/loader-dsl.md) (`input_files`),
[ai-artifacts.md](https://github.com/project-lux/data-pipeline/blob/main/docs/ai-artifacts.md) (AI results),
[subsidiary-idmap.md](https://github.com/project-lux/data-pipeline/blob/main/docs/subsidiary-idmap.md),
and `env.template` in the data-pipeline repository (machine settings).

The key catalogue in data-pipeline's `lux_pipeline/config_schema.py` is
the authoritative list of keys. `lux config check` checks records
against it, and the tables here follow it.

**Contents**

1. [Layout](#1-layout)
2. [How the configuration is read](#2-how-the-configuration-is-read)
3. [What does not belong here: machine settings](#3-what-does-not-belong-here-machine-settings)
4. [Changing the configuration](#4-changing-the-configuration)
5. [The system record](#5-the-system-record)
6. [Default records](#6-default-records)
7. [The globals record](#7-the-globals-record)
8. [Sub-config stores (`config` records)](#8-sub-config-stores-config-records)
9. [Sources (`internal`, `external`, `results`)](#9-sources-internal-external-results)
10. [Maps (`map`)](#10-maps-map)
11. [MarkLogic stores (`marklogic`)](#11-marklogic-stores-marklogic)
12. [Artifacts (`artifact`)](#12-artifacts-artifact)
13. [Rules (`rule`)](#13-rules-rule)
14. [Uploads (`upload`)](#14-uploads-upload)
15. [What `lux config check` checks](#15-what-lux-config-check-checks)
16. [Recipes](#16-recipes)

---

## 1. Layout

```
system/                       the configuration directory (LUX_BASEPATH points here)
  config_cache/
    system.json               settings for the whole pipeline (section 5)
    default_cache.json        defaults for every cache: the Postgres connection (section 6)
    default_ml.json           defaults for every MarkLogic store
    globals.json              names the code uses for AAT / Wikidata concepts (section 7)
    sources.json, maps.json, mls.json, artifacts.json, rules.json, uploads.json
                              "config" records: one per sub-config store below (section 8)
subs/                         the sub-config stores
  sources_cache/<name>.json   sources: internal, external, results (section 9)
  maps_cache/<name>.json      maps: the identity map, reference queues, network map (section 10)
  mls_cache/<name>.json       MarkLogic stores (section 11)
  artifacts_cache/<name>.json artifacts (section 12)
  rules_cache/<name>.json     record rules (section 13)
  uploads_cache/<name>.json   uploads (section 14)
```

Every file is one **record**: a JSON object with a `type`. The file's
name without `.json` is the record's **key**. For most records `name`
must equal the key (sources, artifacts, rules, uploads), and the key is
how commands name the record (`lux config show aat`,
`lux artifact --type pairs`).

Until 2026-12-02 there was a `configs/` level above `system/` and
`subs/`. `lux initialize` still accepts an old checkout.

---

## 2. How the configuration is read

`lux` builds one configuration object per process. The order:

1. **Machine settings** from the environment and the installation's
   `.env` (section 3).
2. **Local overrides** (`LUX_LOCAL_CONFIG`) are read, so they can be
   applied to each record as it is read (below).
3. **The system record**, `system/config_cache/system.json` (or
   `base.json` in older installations). Its keys become settings, except
   those a machine setting already gave.
4. **Every other record of `system/config_cache/`**, in key order.
5. **The sub-config stores**, one `config` record each, in order of
   their keys: `artifacts`, `maps`, `mls`, `rules`, `sources`,
   `uploads`. A store may hold `config` records of its own; those
   stores are read afterwards.
6. **Postgres machine settings** (`LUX_PG_*`) are laid over the cache
   defaults.
7. **Derived records:** each source's `indexes` block becomes artifact
   records (section 9, "Indexes").

Each record is filed by its `type`:

| `type` | What it is | Section |
|---|---|---|
| `system` (or `base`) | Settings for the whole pipeline. One only. | 5 |
| `default` | Defaults for every cache, map or MarkLogic store. | 6 |
| `caches` | Legacy form of the cache defaults, used only when there is no `default` record named `cache`. | 6 |
| `globals` | Concept names the code uses. | 7 |
| `config` | A sub-config store: another directory of records. | 8 |
| `internal`, `external`, `results` | A source. | 9 |
| `map` | A map store. | 10 |
| `marklogic` | A MarkLogic store. | 11 |
| `artifact` | An artifact: a file a build reads that a generator makes or a download fetches. | 12 |
| `rule` | A record rule applied while records are mapped. | 13 |
| `upload` | Files to send off the machine. | 14 |

### One key, one record

A key names one record across every store. A record read later with
the same key **replaces** the earlier one, but only if it is the same
kind of record: a source may replace a source (even of another source
type), an artifact an artifact, and so on. Two kinds under one key stop
the configuration from loading, naming both files. `lux config check`
warns when a record replaces one in an earlier store.

### Disabled records

A source, map, MarkLogic store, `config` record, artifact, rule or
upload with `"disabled": true` is read but treated as not there:
nothing builds it, nothing lists it as configured, and a compiled store
is made without it. `lux config list --disabled` lists them. Other
record types cannot be disabled; trying stops the configuration from
loading.

Disable a record on one machine with a local override (below), not by
editing it here, unless it should be off everywhere.

### Local overrides

A machine's changes to the configuration live outside this repository,
in the directory the `.env`'s `LUX_LOCAL_CONFIG` names (`lux initialize`
makes `<installation>/local`), so `git pull` never meets a local edit:

- `<key>.json` is a [JSON merge patch](https://www.rfc-editor.org/rfc/rfc7386)
  over the record with that key, in whichever store it is. Keys in the
  patch replace the record's; nested objects are merged key by key;
  `null` removes a key.
- A file holding just `null` removes the record on this machine.
- `@<type>.json` patches every record of a type (`@external.json`:
  every external source). It is applied before a record's own patch.

The patches are applied as each record is read, before it is filed, so
`"disabled": true` in a patch switches a record off. Machine settings
from the `.env` still win over a patch of the system record.

Make and remove them with `lux config set|unset ... --local` and
`lux config revert`. `lux config show <key> --effective` shows the record
as this machine reads it.

### Defaults under records

When a cache, map or MarkLogic store is built, the matching `default`
record fills in every key its own record does not have. A source's
record keys win, so a source could name its own Postgres database, for
example.

### Class paths

Every key ending in `Class` names a Python class by dotted path. A path
not starting `lux_pipeline.` is tried as written and then under
`lux_pipeline.`, so `sources.getty.mapper.AatMapper` and
`lux_pipeline.sources.getty.mapper.AatMapper` are the same. Paths from
before the package rename (`pipeline.` and the old category level,
`sources.authorities.lc.`) still work, with a warning; write the new
form. A class key set to `null` switches that component off where the
code allows it (`"acquirerClass": null` on a results record).

### Relative paths

Directory settings (section 3) are relative to `base_dir`. A source key
holding a path is relative to the directory the system record's
`path_types` gives it (`dumpFilePath`: `dumps_dir`). A sub-config
store's `base_dir` is relative to the configuration directory
(`system/`).

---

## 3. What does not belong here: machine settings

This configuration is the same on every machine and is public. What
differs from machine to machine, or is secret, is set in the
installation's `.env` as `LUX_*` variables. See `env.template` in
data-pipeline for the full list with comments. They win over the
system record's keys of the same meaning, which win over the code's
defaults:

| `.env` variable | System record key | Meaning |
|---|---|---|
| `LUX_BASE_DIR` | `base_dir` | The installation's root; relative directories resolve under it. Required (here or there). |
| `LUX_DATA_DIR` | `data_dir` | Data files (token, metatypes, schemas). Required. |
| `LUX_EXPORTS_DIR` | `exports_dir` | Exports. Required. |
| `LUX_DUMPS_DIR` | `dumps_dir` | Downloaded dump files. |
| `LUX_INDEXES_DIR` | `indexes_dir` | Index artifacts and every LMDB (a fast disk). Default `data_dir`. |
| `LUX_TEMP_DIR` | `temp_dir` | Scratch, and the files phases hand each other. Default `<base_dir>/tmp`. |
| `LUX_LOG_DIR` | `log_dir` | Run directories. |
| `LUX_NT_DIR`, `LUX_DISTRIBUTION_DIR` | `nt_dir`, `distribution_dir` | N-Triples and LMDB exports. Default `exports_dir`. |
| `LUX_BACKUP_DIR` | `backup_dir` | `lux backup`. Default `<data_dir>/backups`. |
| `LUX_ARTIFACTS_DIR` | `artifacts_dir` | Artifacts and their manifest. Default `<data_dir>/artifacts`. |
| `LUX_MAX_WORKERS` | `max_workers` | Default worker count. Default: the CPUs less three. |
| `LUX_IDMAP_NAME` | `idmap_name` | The map record that is the identity map. |
| `LUX_MACHINE_ALIAS` | `machine_alias` | The machine's short name: an upload's `{machine}`. |
| `LUX_CANONICAL_IDMAP` | (environment only) | On the production machine only: the idmap LUX is published from, which `lux upload --type wikidata_ids` needs. |
| `LUX_AWS_PROFILE` | `aws_profile` | The `~/.aws` profile for S3. |
| `LUX_GOOGLE_SHEET_ID` | `google_sheet_id` | The curators' sheet (secret: never here). |
| `LUX_GOOGLE_SERVICE_ACCOUNT` | `google_service_account` | The service account key file that reads it. |
| `LUX_CHAI_DSN` | (an AI artifact's `chai`) | The connection string for AI results. |
| `LUX_LOCAL_CONFIG` | | The local override directory (section 2). |
| `LUX_PG_HOST`, `_PORT`, `_USER`, `_PASSWORD`, `_DBNAME` | `default_cache.json` keys | The Postgres connection, laid over the cache defaults. |

The system record here sets none of the directories, and
`default_cache.json` leaves the connection empty for the `.env` to fill.

---

## 4. Changing the configuration

**Edit with `lux config`** or by hand, then check:

```
lux config check                  # every record; exit 1 on an error
lux config check aat ycba         # some
lux config show aat --effective   # as this machine reads it
lux config set aat merge_order 12
lux config edit aat               # $EDITOR, checked before it is saved
lux config new wd2 --type external   # a template to fill in
```

`lux config` writes records as normalized JSON (two-space indent, `/`
unescaped), checks them before writing (section 15), and refuses while a
build is running (`--force` overrides). Problems starting `warning:` do
not stop a write. See
[cli.md](https://github.com/project-lux/data-pipeline/blob/main/docs/cli.md#lux-config).

**For one machine only**, use `--local` (section 2), never an edit to
this checkout.

**Keep this repository and the code in step.** A data-pipeline PR that
adds, renames or retires a key or a `*Class` path makes the same change
here in a companion PR, checks that every file still parses as JSON and
every class path resolves without a legacy warning, and says so in both
PR descriptions. Merge the code first when the configuration needs it.

**When changes take effect.** Each `lux` process reads the configuration
when it starts, so a change reaches the next command (and each phase of
a `lux build`, since every phase is a new process). The web UI rereads
it on request (`/config/_reload`).

**What a change means for the data.** A change to how records are
mapped (a mapper class, a source's `matches`, a rule, a compiled store's
contents) only reaches records when they are mapped again. `lux build`
refuses to start without a full `--clear` when the stores applied at
mapping time (entity judgments, rule tables, record fixes) changed
since the last build that reconciled. A change to a source's index
basis (`indexLoaderClass`, `reconcilerClass`, `mapperClass`,
`namespace`, its `indexes` entry) makes its index artifacts stale.

---

## 5. The system record

`system/config_cache/system.json`, `"type": "system"`: settings for the
whole pipeline. Directory and machine keys (section 3) may be set here
but are left to the `.env`.

| Key | Type | Meaning |
|---|---|---|
| `internal_uri` | URL | The namespace of LUX's own records; YUIDs are minted under it (`https://lux.collections.yale.edu/data/`). |
| `idmap_name` | string | The map record that is the identity map (`idmap`). `LUX_IDMAP_NAME` overrides it, for a sandbox map. |
| `allow_network` | bool | Whether fetchers and harvesters may go to the network. `false` here: builds read the caches; `lux refetch` and `lux harvest` turn fetching on for themselves. |
| `max_distance` | int | How many reference hops from the build's records are built too (3). Farther references are dropped (logged in a run's `w<n>.distance`). |
| `reconcile_min_equivs` | int | A record with fewer equivalents than this, when reconciling by identifier found no new one, is also reconciled by name (3). |
| `debug_reconciliation` | bool | Record how reconciliation connected records (`lux viz` turns it on for its own run). |
| `ok_record_types` | object | The Linked Art classes the pipeline keeps as records, each → the kind of record it is stored as (`"Person": "person"`). |
| `parent_record_types` | object | A concept subclass → the class its identity is kept under (`"Material": "Type"`). |
| `reconcile_record_types` | list | The classes the reconcilers look at. |
| `do_not_reidentify` | list | URI fragments the reidentifier leaves alone (licences and rights statements). |
| `other_external_matches` | list | URI fragments of external namespaces with no configured source. A reference to one is kept as it is; one matching no source and none of these is dropped. |
| `external_uri_rewrites` | object | URI prefix → its canonical form, applied before a URI is split (`http://orcid.org/` → `https://orcid.org/`). The first that matches is applied. |
| `path_types` | object | Source key holding a path → the directory setting it is relative to (`"dumpFilePath": "dumps_dir"`). |
| `validatorClass` | class | The record validator; reads the schemas in `<data_dir>/schema`. |
| `validate_allow_underscore_properties` | bool | Whether properties starting with `_` pass validation. |
| `activitystreams_cache_source` | string | The source whose datacache holds harvested activity stream pages (`activitystreams`). |
| `web` | object | `lux serve` defaults: `{"host": ..., "port": ...}`. The command's options win. |
| `subconfigs` | list | Not read: sub-config stores are `config` records (section 8). Left for older code. |
| `tests_dir` | path | Not read (retired 2026-12-02). |

---

## 6. Default records

`"type": "default"` records give defaults that fill in the keys a
store's own record does not set. `name` says which stores:

- **`cache`** (`default_cache.json`): every cache, including each
  source's datacache and recordcache and the Postgres maps.
- **`map`**: every map.
- **`ml`** or **`marklogic`** (`default_ml.json`): every MarkLogic
  store.

Cache keys:

| Key | Type | Meaning |
|---|---|---|
| `host` | string | Postgres host; empty for the local socket. `LUX_PG_HOST`. |
| `port` | int | Postgres port. `LUX_PG_PORT`. |
| `user` | string | Postgres user; empty for the operating-system user. `LUX_PG_USER`. |
| `password` | string | Postgres password. Leave it empty here: `LUX_PG_PASSWORD`. |
| `dbname` | string | Postgres database. `LUX_PG_DBNAME`. |
| `overwrite` | bool | Whether a write replaces a record already there. |
| `cursor_size` | int | Rows a server-side cursor fetches at a time. |
| `base_dir` | path | Filesystem caches: the directory they live under. |
| `json_format` | any | Filesystem caches: how JSON is written: `"compact"`, `"normalized"` (2-space indent) or ujson options. |
| `json_schema` | object or path | Filesystem caches: a JSON Schema every record written is checked against. |
| `connect`, `change_types`, `refresh_delta`, `export_path` | | Not read. |

`default_ml.json` gives `storeClass` and `database` (section 11).

A `"type": "caches"` record is the older form of the cache defaults.
It is used only when there is no `default` record named `cache`.

---

## 7. The globals record

`globals.json`, `"type": "globals"`: names the code uses for particular
concepts, each mapped to an identifier:

- a string starting `3` is an AAT id (`"primaryName": "300404670"`);
- one starting `Q` is a Wikidata item (`"Species": "Q7432"`);
- one starting `http` is a URI.

When the configuration is built for a phase, each is looked up in the
identity map and the code uses its YUID. A name the code does not use is
harmless. Changing a value changes what every mapper writes for that
concept.

---

## 8. Sub-config stores (`config` records)

A `"type": "config"` record in `system/config_cache/` names another
directory of records, read after the configuration directory (section
2). The records in it are filed exactly as if they were in the
configuration directory.

| Key | Type | Meaning |
|---|---|---|
| `name` | string | Required. The store reads `<base_dir>/<name>_<tabletype>/`. |
| `base_dir` | path | Required. Relative to the configuration directory (`../subs`). A directory that does not exist is an error. |
| `tabletype` | string | The directory suffix (default `cache`: `<name>_cache`). |
| `datacacheClass` | class | The store's class. Default (and for plain `FsCache`): the configuration store, which writes normalized JSON and checks records against the catalogue. |
| `json_format`, `json_schema` | | As in section 6; a configuration store defaults to normalized JSON and the catalogue's schema. |
| `disabled` | bool | `true`: none of the store's records are read. |

The `harvesterClass`, `loaderClass`, `downloaderClass` and
`fetcherClass` keys in some of these records are not read.

---

## 9. Sources (`internal`, `external`, `results`)

A source is somewhere records come from, with the components that
handle them: a datacache of raw records, a recordcache of mapped
Linked Art records, a mapper, and optionally a loader, downloader,
harvester, fetcher, reconciler and indexes.

- **`internal`**: Yale's units (ycba, yuag, ils, ypm, ipch, pmc, ...).
  A build starts from their records; `--source all` for reconcile and
  merge means these.
- **`external`**: authorities (aat, ulan, tgn, lcnaf, lcsh, wikidata,
  viaf, geonames, ...). Their records are reached through references.
- **`results`**: what the build makes: `merged` (one record per
  identity) and `marklogic` (the MarkLogic export's mapper).

The source's `name` must equal its key. It also starts the names of its
Postgres tables (`<name>_data_cache`, ...), so it must be lower-case
letters, digits and `_`, starting with a letter or `_`, at most 40
characters.

### Identity and URIs

| Key | Type | Meaning |
|---|---|---|
| `name` | string | Required. Equal to the key. |
| `type` | string | `internal`, `external` or `results`. |
| `namespace` | URL | Required. The namespace of the source's URIs: a record's URI is the namespace plus its identifier. Also its prefix in the identity map. |
| `matches` | list | URI fragments that mark a URI as this source's. The first entry must end exactly where the namespace does (below). |
| `merge_order` | int | Precedence when records of one identity are merged: lower wins. |
| `wikidata_property` | list | The Wikidata properties holding this source's identifiers (`["P1014"]` for AAT). The Wikidata reconciler looks equivalents up by them, the Wikidata mapper makes equivalent URIs from them, and `wikidata_source_differents` reads them. Must agree with the Wikidata source's code lists (`lux config check` warns). |

**How a URI is matched to a source.** A URI from any record is first
rewritten by the system record's `external_uri_rewrites`. Then the
sources' `matches` are tried, internal sources first, then external,
each source's entries in order; the first entry found wins. An entry
counts only where the URI's host starts: after the scheme, slashes and
whole host labels, never inside a path. So `vocab.getty.edu/aat/`
matches `http://vocab.getty.edu/aat/300033618` and
`https://vocab.getty.edu/aat/300033618`, but a URI with that text inside
its path does not. The **identifier** is what follows the entry. The
**canonical URI** is the source's `namespace` plus the identifier.

So the first `matches` entry must end where the `namespace` ends. If it
stops short, part of the namespace stays in every identifier and
canonical URIs come out as `.../namespace//x`, which no record is ever
stored under. `lux config check` reports this as an error.

A URI matching no source is kept if it contains one of the system
record's `other_external_matches`, and dropped otherwise. A URI wrapping
another source's URI (`<namespace of A><URI of B>`) names nothing.

### Components

Each is a class path (section 2). Leaving a key out uses the default;
`null` switches the component off where that is allowed.

| Key | Default | Meaning |
|---|---|---|
| `mapperClass` | `process.base.mapper.Mapper` | Raw record → Linked Art. |
| `loaderClass` | `process.base.loader.Loader` | Dump files → datacache (`lux load`). |
| `downloaderClass` | `process.base.downloader.BaseDownloader` | Dump files from the web (`lux download`). `null`: none. |
| `fetcherClass` | `process.base.fetcher.Fetcher` | One record from the web. Built only when `fetch` is set (below). |
| `harvesterClass` | internal: `process.base.harvester.ASHarvester`; others: none | Reads change feeds (`lux harvest`). `sources.wikidata.harvester.WikidataHarvester` needs no feed: it brings the items the last build used up to date. |
| `harvestProtocolClass` | | How the harvester reads pages (`sources.getty.harvester.GettyProtocol`). |
| `acquirerClass` | `process.base.acquirer.Acquirer` | Gets a record: from the caches, fetching and mapping as needed. `null` on results records. |
| `reconcilerClass` | none | The source's reconciler: finds the source's records for names and identifiers in other records. |
| `indexLoaderClass` | none | Builds the source's reconciliation indexes from its datacache (below). |
| `datacacheClass` | `storage.cache.postgres.DataCache` | The raw-record cache. |
| `recordcacheClass` | internal and results: `storage.cache.postgres.InternalRecordCache`; external: `...ExternalRecordCache` | The mapped-record cache. `merged` uses `MergedRecordCache`. `null` only on a results record with no records of its own (`marklogic`). |
| `testerClass` | | A tester. |

### Fetching and harvesting

| Key | Type | Meaning |
|---|---|---|
| `fetch` | URL template | Fetch one record: `{identifier}` is replaced (`"https://vocab.getty.edu/aat/{identifier}.jsonld"`). Gives the source a fetcher. `null` or left out: no fetcher, so the source only has the records it holds. |
| `networkmap_name` | string | The map that records failed fetches (default `networkmap`). |
| `activitystreams` | list | ActivityStreams collections the harvester reads. |
| `activitystreams_cache_source` | string | The source whose datacache holds the harvested pages. |
| `ignore_sources_for_records` | list | Read by the acquirer: when the source's own name is in it, a record the source does not hold is never fetched (and `lux refetch` skips the source). |

Whether a fetcher actually goes to the network is the system record's
`allow_network`.

### Dump files

What `lux download` fetches and `lux load` reads. See
[loader-dsl.md](https://github.com/project-lux/data-pipeline/blob/main/docs/loader-dsl.md);
`lux guess-dump-type --source NAME` writes an `input_files` block from
the files on disk.

| Key | Type | Meaning |
|---|---|---|
| `input_files` | object | Dump files by load type (`records`, `export`): a list of `{url, path, type, slice, identifier, include, checksum, decompress}`. `path` is relative to the source's `dumps_dir`; `type` is the loader-DSL format (`tar.gz/json`, `lines.gz/tabjson`); `slice: "files"` gives each file to one worker; `decompress` (`bz2`, `gz`) saves the file decompressed. |
| `remoteDumpFile`, `dumpFilePath` | URL, path | The older one-file form: where the dump is downloaded from, and where it is saved (relative to `dumps_dir`). |
| `download_connections` | int | Connections to fetch each big file over (default 1, at most 8), a piece on each, where the server gives byte ranges. No more than the server allows: Wikimedia's own limit is 3, and we keep to that on its mirrors. |
| `dumpFileType` | string | The older form's format, e.g. `tar.gz/json`. |
| `dumps_dir` | path | The source's own directory under `dumps_dir`. |
| `rsync` | any | Copy the dump with rsync instead: a source (`rsync://host/module/path/`, `host::module/path`) or `{source, path, include, exclude, options, delete, type}`, or a list. |
| `s3` | any | Copy from S3, as `aws s3 sync` would: `s3://bucket/prefix/` or `{source, path, include, exclude, delete, unsigned, region, type}`, or a list. |
| `totalRecords` | int | How many records the dump holds, for progress bars. |
| `downloadMdUrl`, `downloadUrlBase`, `downloadXPath` | | Read by particular downloaders (ror, oclc, orcid) to find the current dump. |
| `shards` | int | orcid: how many files the summaries dump is split into (default 24). |
| `externalLinksPath` | path | LC's external links file, merged into the records by the LC loader. |

### Indexes

```json
"indexes": {"reconcile_label": {}, "reconcile_id": {"maxAgeDays": 30}}
```

`indexes` names the source's reconciliation indexes: `reconcile_label`
(names → records) and `reconcile_id` (other sources' identifiers →
records). Each becomes an **artifact** named `<source>.<index>`
(`lcnaf.reconcile_label`), derived when the configuration is read, with
no record of its own. Its file is `<indexes_dir>/artifacts/<source>.<index>.lmdb`,
and `lux artifact` makes it. An entry may set:

| Key | Default | Meaning |
|---|---|---|
| `maxAgeDays` | 90 | Older than this: stale (a warning). |
| `errorAgeDays` | none | Older than this: an error. |
| `maxShrink` | 0.5 | Refuse to replace it with one whose row count drops by more than this fraction. |
| `mapExponent` | the source's `mapSizeExponent`, else 30 | The LMDB map size as a power of two. |

The source's `indexLoaderClass` makes them from its datacache, except
where the source's loader writes an index's rows while `lux load` reads
the dump (wikidata's and VIAF's `reconcile_id`). The index then needs a
load first. `path`, `indexClass` and the old `reconcileDbPath`-style
keys are retired and an error. Reconcile refuses to start while an
index is missing or out of date (`--skip-missing-indexes` runs without
it). See
[artifacts.md, "Source indexes"](https://github.com/project-lux/data-pipeline/blob/main/docs/artifacts.md#source-indexes).

| Key | Type | Meaning |
|---|---|---|
| `indexes` | object | As above. |
| `mapSizeExponent` | int | The default LMDB map size of the source's indexes (default 30). |

### Validation and other keys

| Key | Type | Meaning |
|---|---|---|
| `validate_on_acquire` | bool | Validate each record as it is mapped. |
| `raise_on_validation_error` | bool | With `validate_on_acquire`: fail on an invalid record. |
| `portal` | true or string | Internal sources only. `lux portal` tags the merged records this source's records lead to: `true` with the source's name, a string with that tag. |
| `idmap_name` | string | Results: the identity map the records are keyed by. |
| `trash_non_yale_images` | bool | `merged`: drop images that are not Yale's. |
| `allowed_licenses` | list | wikimedia: licence codes an image may have (default `pd`, `cc0`, `cc-by-4.0`, `cc-by-sa-4.0`). |
| `image_extensions` | list | wikimedia: file extensions of images shown. |
| `debug` | any | The acquirer's debug flag. |
| `disabled` | bool | Section 2. |

A mapper may read keys only it knows; a key not in the catalogue is
allowed but not type-checked.

### Results sources

`merged` has the `namespace` of LUX's records, `idmap_name`,
`recordcacheClass` `storage.cache.postgres.MergedRecordCache`,
`mapperClass` `sources.lux.final.mapper.Cleaner` (the final clean-up of
a merged record), `reconcilerClass`
`sources.lux.final.reconciler.GlobalReconciler` (the pairs store's
same-as and different-from links) and `"acquirerClass": null`.

`marklogic` has `"recordcacheClass": null`: it holds no records. Its
`mapperClass` makes the MarkLogic documents as `lux export --type
marklogic` writes them.

---

## 10. Maps (`map`)

`subs/maps_cache/`: key-value stores the pipeline keeps besides the
caches.

| Map | Class | What it is |
|---|---|---|
| `idmap` | `storage.idmap.postgres.IdMap` | The identity map: every record URI → its YUID. The system record's `idmap_name` names it. Its loss changes every published URI: it is backed up after every identify (`idmap_backup`, section 14). |
| `all_refs`, `done_refs` | `storage.idmap.postgres.ReferenceMap` | The reference queues reconcile fills and write-refs empties. |
| `networkmap` | `storage.idmap.postgres.NetworkOperationMap` | Fetches that failed, so they are not tried again. |

| Key | Type | Meaning |
|---|---|---|
| `name` | string | Required. Maps are looked up by name, which must be unique, and must be valid as a Postgres table name (as for sources). |
| `storeClass` | class | Required. The store. |
| `tableName` | string | Postgres maps: the table (default the map's name). Same naming rule. |
| `keepMissing` | list | Postgres idmap: source names or URI prefixes `lux pg-maintain --expire-yuids` never expires. A YUID with any member under one is kept whole. |
| `masterMap` | string | A subsidiary idmap: the map it is a partial view of. |
| `prefix_map_out` | object | Short prefix → namespace for the keys the map stores (`"yuid": "https://lux.collections.yale.edu/data/"`). |
| `base_dir` | path | Filesystem maps: the directory of the map's file. |
| `host`, `port`, `db`, `maxItems` | | Redis maps (no longer used by the live configuration). |
| `disabled` | bool | Section 2. |

---

## 11. MarkLogic stores (`marklogic`)

`subs/mls_cache/`: MarkLogic servers. `default_ml.json` gives every one
its `storeClass` (`storage.marklogic.rest.MarkLogicStore`) and
`database` (`lux-content`).

| Key | Type | Meaning |
|---|---|---|
| `name` | string | Required, unique. |
| `rest`, `search`, `sparql` | URL | Required. The REST documents, search and SPARQL endpoints. |
| `auth` | object | Required. `{"type": "HTTPDigestAuth", "user": ..., "password": ...}`. Leave the password empty in this public repository. |
| `storeClass` | class | The store (default from `default_ml.json`). |
| `database` | string | The content database (default `lux-content`). |
| `verify_ssl` | bool | Whether to verify TLS certificates (default true). |
| `apps` | string | Read by the store. |
| `xquery` | URL | Not read. |
| `disabled` | bool | Section 2. |

---

## 12. Artifacts (`artifact`)

`subs/artifacts_cache/`: files a build reads that the pipeline makes
(a generator), downloads, or copies in, each recorded in a manifest with
when, by which code and configuration, and what it checksums to.
`lux artifact` makes them and `lux build`'s artifacts phase makes the
stale ones. See
[artifacts.md](https://github.com/project-lux/data-pipeline/blob/main/docs/artifacts.md).

There are four kinds:

- **Generated**: a `generatorClass` that asks a service or reads the
  datacaches (Getty's distinguished-from pairs, Wikidata's differents,
  the curators' sheet, AI results).
- **Downloaded**: download keys (`input_files`, `remoteDumpFile`, or
  `downloaderClass`), with either no `generatorClass` or one built on
  `Download` that reads the files (`NtPairs`, `TableDownload`).
- **Copied**: a file made outside the pipeline, copied in (`PairFile`,
  `UriJudgments`, `TableFile`, `ReplacementFile`).
- **Compiled stores**: an LMDB file compiled from other artifacts, its
  `artifacts` (members): `entity_judgments`, `record_fixes`,
  `rule_tables`, `pairs`. Mappers and reconcilers read these stores.

### Keys every artifact takes

| Key | Type | Meaning |
|---|---|---|
| `name` | string | Required, equal to the key. Must not be `<source>.<index>` of a source's index. |
| `generatorClass` | class | What makes the files. Leave it out for a plain download. |
| `files` | list | Required. The files, relative to `artifacts_dir` (an `.lmdb` file: to `<indexes_dir>/artifacts`). Each file belongs to one artifact. |
| `sources` | list | Sources the artifact is made from: each must be configured and its datacache loaded before it is made. A source loaded since makes it stale. |
| `artifacts` | list | A compiled store's members, in order: a later member wins where two disagree. |
| `inputs` | list | Artifacts the generator reads but is not compiled from (`lcnaf.reconcile_label`): each made first; one made again since makes this stale. |
| `maxAgeDays` | int or null | Older than this: stale, a warning (`lux artifact --stale` and the build make it again). Null: never by age. |
| `errorAgeDays` | int or null | Older than this: an error, and the build stops if making it again fails. Null: never by age. Must be more than `maxAgeDays`. |
| `maxShrink` | number | Refuse to replace a file whose row count drops by more than this fraction (default 0.5) without `--force`. |
| `note` | string | What it is for, for people. |
| `disabled` | bool | Section 2. A disabled member is left out of its stores. |

Download keys (for a downloaded artifact):

| Key | Meaning |
|---|---|
| `input_files` | `{type: [{url, path, checksum}]}`, each `path` one of `files`. |
| `remoteDumpFile`, `dumpFilePath` | One URL and where it is saved (one of `files`). |
| `downloaderClass` | A source downloader that finds the URL behind a splash page. Naming one makes the record a download. |
| `download_verify_ssl` | Verify the download's TLS certificate (default true). |
| `download_connections` | Connections to fetch each big file over (default 1). |
| `rsync`, `s3` | As for sources (`rsync` and `s3` downloads of artifacts are refused for now). |

### Stale: warning or error

An artifact is an **error** when it was never made, a file is missing,
it is past `errorAgeDays`, or a source it needs is not configured or not
loaded. It is a **warning** when it is past `maxAgeDays`, its record or
generator changed, a source's datacache or a member or input changed
since, or it is a stand-in (published with `lux artifact --from-file`
when its generator could not run). A change to the record, even one
only to `note`, makes the artifact stale, since the manifest keeps the
record's checksum.

### Generators and their keys

Keys not listed in the table above are the generator's own. A generator
checks its required keys, and `lux config check` warns of a key neither
the catalogue nor the generator knows (a typo would otherwise be
ignored).

**`lux_pipeline.artifacts.sheets.SheetArtifact`** (`google_sheets`): the
curators' Google Sheet. The sheet is the `.env`'s
`LUX_GOOGLE_SHEET_ID`, never this repository. `files` lists which tabs
to keep, from `sameAs/google.csv`, `differentFrom/google.csv` (Same As
and Different From tabs), `xpath_fixes.json` (Fixes),
`replacements.json` (Replacements) and `parenthetical_places.json`
(Parenthetical Places). A member of `pairs`, `record_fixes`,
`entity_judgments` and `rule_tables`. `lux build` makes it every build.
No keys of its own.

**`lux_pipeline.artifacts.getty.DistinguishedFrom`** (`getty_differents`):
Getty's distinguished-from pairs, a member of `pairs`.

| Key | Meaning |
|---|---|
| `predicates` | Required. `{file: predicate URI}`: each file gets the pairs that predicate joins. A predicate with no pair is an error. |
| `endpoint` | SPARQL endpoint (default `https://data.getty.edu/vocab/sparql`). |
| `timeout` | Seconds (default 600). |

**`lux_pipeline.artifacts.getty.ReplacementUris`**: Getty's replaced
ids (`dct:isReplacedBy`), a member of `entity_judgments`. Optional
`endpoint`, `query`, `timeout`. The live record uses
**`ReplacementFile`** instead, a copy of Getty's last answer (Getty's
new endpoint no longer says).

**`lux_pipeline.artifacts.getty.SparqlUriJudgments`**: every URI a query
selects, each given `judgment`; a member of `entity_judgments`.
Required `query` (selecting `?uri`) and `judgment`; optional `endpoint`,
`timeout`.

**`lux_pipeline.artifacts.languages.LanguageTypes`** (`type_overrides`):
language concepts in Wikidata, the AAT and LC, judged to be Languages;
a member of `entity_judgments`.

| Key | Default | Meaning |
|---|---|---|
| `wikidataEndpoint` | `https://query.wikidata.org/sparql` | |
| `gettyEndpoint` | `https://data.getty.edu/vocab/sparql` | |
| `codeProperties` | `["P218", "P219", "P220"]` | Wikidata items with any of these (ISO 639 codes). |
| `aatRoot` | `300389739` | The AAT concept whose descendants are languages. |
| `aatFrom` | none | A list of AAT URIs to use instead of asking Getty: a path relative to `data_dir`, absolute, or `package:<package>/<path>`. |
| `lcVocabularies` | `["languages"]` | LC vocabularies whose ids are languages. |
| `timeout` | 300 | Seconds. |

**`lux_pipeline.artifacts.wikidata.BotEdits`** (`wikidata_lux_id_edits`):
a bot's edits to one property on Wikidata, for the `wikidata_ids`
upload. No build reads it, so it is disabled here and switched on with a
local override on the production machine.

| Key | Default | Meaning |
|---|---|---|
| `users` | required | Every account it has run as. |
| `property` | required | The property, `P...`. |
| `perMinute` | 10 | Requests a minute: Wikidata allows 10 to a client that gives no contact, 200 to one that does. |
| `userAgent` | the pipeline's, with no contact | Who the requests say they are from. An address or a URL in it is a contact. |

**`lux_pipeline.artifacts.pairs.SparqlPairs`** (`wikidata_differents`,
`wikidata_merged`):
pairs a SPARQL endpoint gives, one file per query; a member of `pairs`.

| Key | Meaning |
|---|---|
| `relation` | Required. `sameAs` or `differentFrom`. |
| `endpoint` | Required. |
| `queries` | Required. `{file: SPARQL selecting ?from ?to}`. A query giving no pair is an error. |
| `timeout` | Seconds (default 600). |

**`lux_pipeline.artifacts.wikidata.SourceDifferents`**
(`wikidata_source_differents`): two Wikidata items said to be different,
each with an identifier in the same authority, make those identifiers
different. `relation`, `endpoint`, `timeout` as above, plus:

| Key | Meaning |
|---|---|
| `properties` | Required. `{file: Wikidata property}`, one per authority. |
| `query` | Required. One query with `{property}` where the property goes. |

**`lux_pipeline.artifacts.pairs.NtPairs`** (`dnb_mappings`,
`bnf_links`): downloaded N-Triples files whose links become pairs; a
member of `pairs`. Download keys as above, plus:

| Key | Meaning |
|---|---|
| `relations` | Required. `{predicate URI: "sameAs" or "differentFrom"}`. Name `skos:exactMatch` only, never `skos:closeMatch`: a close match is not the same entity, and taking close matches as same-as chained unrelated records into one identity. |
| `include` | For a tar: globs of the members to read (default every `.nt` / `.nt.gz`). A glob matching nothing is a warning. |
| `rewrites` | `{regular expression: replacement}`, the first that matches applied once, to mend URIs before they are matched. |

**`lux_pipeline.artifacts.pairs.PairFile`** (`yul_wiki_recon`): a CSV of
pairs made outside the pipeline, copied in; a member of `pairs`.
Required `relation`; `from` as below.

**`lux_pipeline.artifacts.copied.UriJudgments`**
(`unidentified_people_ulan`): a list of URIs, each given `judgment`; a
member of `entity_judgments`. Required `judgment`
(`{"id": null}`: references to these URIs are unlinked and their
records dropped); `from` as below.

**`lux_pipeline.artifacts.copied.TableFile`** and **`TableDownload`**
(`ils_ycba_links`): tables for the record rules, copied in or
downloaded; members of `rule_tables`. Required `tables`
(`{file: table name}`). A `.json` file is one object, each key a row; a
`.csv` file's first cell is a row's key and its other cells the value.

**Copied files' `from`**: `{file: path}`, where each of `files` is copied
from: a path relative to `data_dir`, an absolute path, or
`package:<package>/<path>` for a file kept in the data-pipeline codebase
(`package:lux_pipeline.sources.getty/data/getty_replacement_uris.json`).
Without `from`, `<data_dir>/<file>`. A source file changed since the
copy makes the artifact stale.

**`lux_pipeline.artifacts.ndl.SubjectRedirects`**
(`ndl_subject_redirects`): Japan's (NDL's) subject headings, each
`ndlna` URI Wikidata's P349 gives one replaced by its `ndlsh` URI; a
member of `entity_judgments`. `sources` japansh, which must be loaded
before it can be made.

| Key | Default | Meaning |
|---|---|---|
| `subjects` | `japansh` | The subject headings source. |
| `names` | `http://id.ndl.go.jp/auth/ndlna/` | The namespace the subjects are wrongly named in. |

**`lux_pipeline.artifacts.periods.PeriodsByName`** (`periods_by_name`):
the library's and LCSH's period records keyed by the span their names
say (`1800-1900` = `19th century`): a table for the
`PeriodComponents` rule and same-as pairs. `sources` ils, lcsh.

| Key | Default | Meaning |
|---|---|---|
| `library` | `ils` | The library source. |
| `subjects` | `lcsh` | The subject headings source. |
| `table` | `periods_by_name` | The rule table it writes. |

**`lux_pipeline.artifacts.places.PlaceParentheticals`**
(`place_parentheticals`): the parenthetical in library place names
(`Lyon (France)`) → the parent place and a place type, two rule
tables and a report of the unresolved. `sources` ils, lcnaf, lcsh,
wikidata; `inputs` the LC label indexes.

| Key | Default | Meaning |
|---|---|---|
| `library` | `ils` | |
| `authorities` | `["lcnaf", "lcsh"]` | Whose label indexes and datacaches resolve a parenthetical, in order. |
| `wikidata` | `wikidata` | Used for a TGN id when the LC record has none. |
| `parents_table` | `parenthetical_places` | |
| `types_table` | `parenthetical_place_types` | |
| `types`, `aliases` | the package's `place_types.csv`, `place_aliases.csv` | Curated lists. |

**`lux_pipeline.artifacts.ai.AiResults`** (`ai_links`): AI results from
chai, one artifact per task, one `.lmdb` file. See
[ai-artifacts.md](https://github.com/project-lux/data-pipeline/blob/main/docs/ai-artifacts.md).

| Key | Default | Meaning |
|---|---|---|
| `task` | required | The chai task. |
| `versions` | required | The task versions taken. |
| `chai` | `LUX_CHAI_DSN` | The machine setting holding the connection string (never the string itself). |
| `valueSchema` | none | A JSON Schema each value must meet (else the processor's). |
| `processorClass` | none | What the values do: `lux_pipeline.artifacts.ai_links.Links` (same-as / different-from pairs, a member of `pairs`) or `...ai_classes.ClassOverride` (class judgments, a member of `entity_judgments`). |
| `minConfidence` | none | Processors: ignore values below this confidence. |

A change to `task`, `versions` or `valueSchema` makes the next make a
full pull.

**Compiled stores**, `lux_pipeline.artifacts.stores.*`: one `.lmdb`
file each, and the required `artifacts` list of members. Each member
must give what the store compiles, and no member may be compiled from
the store itself. A bad row is left out, logged and listed in the
manifest (a warning until made without any), and the store is made
with the rest.

| Store | Class | Members give | Read by |
|---|---|---|---|
| `entity_judgments` | `entity_judgments.EntityJudgments` | Judgments on URIs: replace by another URI, drop (`id: null`), or change class. Chains are followed. | Every mapper, as records are mapped. |
| `record_fixes` | `record_fixes.RecordFixes` | Edits to particular records (`DELETE`, `UPDATE`, `APPEND`, `UNLINK` by path). | Every mapper, last; the merged mapper by YUID. |
| `rule_tables` | `rule_tables.RuleTables` | `(table, key, value)` rows for the rules (section 13). A later member wins a key. | The rules. |
| `pairs` | `pairs.Pairs` | Same-as and different-from pairs. Different-from wins over same-as. | The merged reconciler, identify, every mapper. |

---

## 13. Rules (`rule`)

`subs/rules_cache/`: changes applied to records as they are mapped,
after the entity judgments and before the record fixes. Each reads a
table from the `rule_tables` store. See
[artifacts.md, "Record rules"](https://github.com/project-lux/data-pipeline/blob/main/docs/artifacts.md#record-rules).

| Key | Type | Meaning |
|---|---|---|
| `name` | string | Required, equal to the key. |
| `ruleClass` | class | Required. The rule. |
| `table` | string | Required. The rule table it reads. |
| `sources` | list | Required. The sources whose mappers apply it, each configured. |
| `classes` | list | The record classes it looks at (default: the rule class's). |
| `mode` | string | One of the rule class's modes (default its first): `replace` (the rule's value replaces the property's), `add_if_none` (only a record without the property gets it), `append` (added beside what is there). |
| `note` | string | What it is for. |
| `disabled` | bool | Section 2. |

Rule classes, `lux_pipeline.artifacts.rules.*`:

| Class | Classes | Modes | Does |
|---|---|---|---|
| `places.ParentheticalPlace` | Place | `replace`, `add_if_none` | A place named `Name (Parent)` gets `part_of` Parent, from the table (text → place URI). |
| `places.ParentheticalPlaceType` | Place | `append`, `add_if_none` | A place whose parenthetical (or a piece of it) names a type gets it in `classified_as`. |
| `periods.PeriodComponents` | | `replace` | An LCSH heading's period components get their records by label; one the table does not know is left out. |
| `identifiers.IdentifierLookup` | | `append`, `replace`, `add_if_none` | References to the URIs the table gives the record's identifier. Required `prefix` (the identifier's prefix, `ils:yul:`) and `referenceType` (the class referred to); optional `property` (default `about`). |

A rule whose table no `rule_tables` member gives changes nothing (a
warning). A table no rule reads is not compiled (a warning: a misspelt
name).

---

## 14. Uploads (`upload`)

`subs/uploads_cache/`: files to send off the machine, to S3. `lux
upload` runs them; `lux build` runs those whose `after` names a phase
when the phase is done, and `lux update` the idmap backups after its
identify step and those with `after: update` after its export step.
Credentials are always the machine's own.

| Key | Type | Meaning |
|---|---|---|
| `name` | string | Required, equal to the key. |
| `uploaderClass` | class | Which files go (default `lux_pipeline.process.base.uploader.FileUploader`). |
| `dest` | string | Required. `s3://bucket/prefix/`. `{name}`, `{machine}` (the machine alias), `{host}`, `{date}` and `{token}` are filled in when the upload starts. |
| `region` | string | The bucket's region, when the default cannot reach it. |
| `after` | string | A `lux build` phase: run when it is done; or `update`: `lux update` runs it after its export step (its patch files). |
| `required` | bool | `true`: `lux build` refuses to start (without `--force`) when the machine cannot write to `dest` or what it uploads changed since it was last uploaded. |
| `note` | string | What it is for. |
| `disabled` | bool | Section 2. |

**`FileUploader`**: the files below a directory, each to the same path
below `dest`. Required `from` (a directory setting: `exports_dir`,
`nt_dir`, `distribution_dir`, ...); optional `path` (a directory below
it), `include` and `exclude` (globs on the name or path). Hidden files
and partial files are never sent.

The records: `nt_export` (the N-Triples in `nt_dir`: the discovery
QLever's `lux export --type nt` files and the reference graph's `--type
refs`) and `lmdb_export` (the distribution stores' `data.mdb` under each
`<name>.lmdb/` in `distribution_dir`), both to
`s3://yale-lux-data/exports/{machine}/{date}/...` and both `after:
export`: `lux build`'s export phase makes the four exports (MarkLogic,
refs, N-Triples, LMDB) and then runs them (by hand: `lux upload --type
nt_export`, `--type lmdb_export`).

**`UpdatePatchUploader`** (`update_export`, `after: update`): an
incremental update's patch files, exactly the files its
`P/work/export.json` names, each to its name below `dest`
(`s3://yale-lux-data/exports/{machine}/updates/`), the manifest last so
a reader that sees it knows the rest arrived. `lux update` runs it after
its export step; `lux upload --type update_export --file <the update's
prefix>` sends one update's files again. A full build never sends the
whole dataset through it, and an update never sends the whole dataset.

**`LuxIdUploader`** (`wikidata_ids`): plans what Wikidata's Yale LUX IDs
should be, for a person to check. It sends nothing, `lux upload --all`
and `lux build` leave it out, and it runs only where `LUX_CANONICAL_IDMAP`
is set. Its `dest` is `https://www.wikidata.org/`; `maxChange` (0.25) is the
share of the IDs there a plan may replace or remove before it is refused.
It reads the `wikidata_lux_id_edits` artifact (`edits` names another).

**`IdmapBackupUploader`** (`idmap_backup`): backs up the identity map
and sends it, then points `<dest>latest-<map>.json` at it. Optional
`map` (default the `idmap_name` map) and `keep` (local copies kept,
default 2). Stale when the map changed since the latest backup. A build
refuses to start when no upload backs up the idmap.

---

## 15. What `lux config check` checks

For each record:

- **The schema**: its `type` is known; the keys its type requires are
  there and filled in; every catalogued key has the right type.
- **Names**: a source's, artifact's, rule's or upload's `name` equals its
  key; map and MarkLogic names are unique; source and map names (and
  `tableName`) are valid Postgres table names. A key is used by one kind
  of record only.
- **Classes**: every `*Class` value imports; a pre-rename path is a
  warning.
- **Sources**: the first `matches` entry ends where the `namespace` does
  (an error, unless the mapper has its own identifier handling, then a
  warning); `wikidata_property` agrees with the Wikidata source's lists
  (warnings); the `indexes` block uses known names and keys.
- **Artifacts**: files relative, not repeated across artifacts; ages
  non-negative, the warning age before the error age; a generator or
  something to download; the generator's required keys present, unknown
  keys a warning; `sources` configured; a store's members configured,
  giving what it compiles, and no cycles; `inputs` configured, no cycles.
- **Rules**: `ruleClass` a rule, `sources` configured, `classes` Linked
  Art classes, `mode` one the class has, its required keys present; a
  warning without a `rule_tables` store, or when two rules read one
  table with different classes.
- **Uploads**: `dest` an `s3://` URL with known placeholders, the
  uploader's required keys present, unknown keys a warning.
- **Stores**: a record that replaces one of the same key in an earlier
  store is a warning.
- **Local overrides**: each record as patched is checked, and a patch
  that changes no record is a warning.

Problems starting `warning:` do not stop `lux config` writing a record.

---

## 16. Recipes

**Add an external source.**

```
lux config new newsrc --type external          # prints a template
lux config new newsrc --store sources --file newsrc.json   # after filling it in
lux guess-dump-type --source newsrc            # an input_files block from its dump
lux config check newsrc
```

At least `namespace`, `matches` (the first ending where the namespace
does), `fetch` if records can be fetched one by one, `merge_order`,
`mapperClass`, and `wikidata_property` if Wikidata has the source's
identifiers. Add `reconcilerClass`, `indexLoaderClass` and `indexes`
to reconcile against it, then make its indexes with
`lux artifact --source newsrc`.

**Switch something off on one machine.**

```
lux config set ypm_new disabled true --local
lux config revert ypm_new                      # back on
```

**Switch something off everywhere.** Set `"disabled": true` in its
record here, in a PR. A disabled member drops out of its compiled
stores the next time they are made.

**Add a file of pairs made by hand.** Put the CSV in the data-pipeline
codebase (or `data_dir`), add a `PairFile` artifact with `relation`,
`files` and `from`, and add its name to `pairs`' `artifacts`. Then
`lux artifact --type <name>` makes it and the `pairs` store.

**Add a rule.** Give its table a source (a sheet tab, a `TableFile`, a
generator) as a member of `rule_tables`, then add the `rule` record
naming the table, its `ruleClass`, `sources` and `mode`. The rule acts
on records as they are mapped again.

**Send exports somewhere.** Add an `upload` record with
`FileUploader`, `from: "exports_dir"`, `include` globs and a `dest`;
set `after: "export"` for `lux build` to send them after the export
phase. Check with `lux upload --type <name> --check`.

**Change an artifact's schedule.** Change its `maxAgeDays` /
`errorAgeDays`. Any change to its record makes it stale, so the next
`lux artifact --stale` (or build) makes it again.
