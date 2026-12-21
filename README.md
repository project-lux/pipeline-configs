# pipeline-configs
Openly available configurations for the data processing pipeline

[docs/configuration.md](docs/configuration.md) explains how the pipeline reads
this configuration, every kind of record and every key, and how to change it.

## This machine's settings

The configuration is the same on every machine. What differs, the
directories, the number of workers, the identity map's name and the
Postgres connection, is set in the `.env` of the installation that uses
it: see `env.template` in
[data-pipeline](https://github.com/project-lux/data-pipeline/blob/main/env.template).
`LUX_BASE_DIR`, `LUX_DATA_DIR` and `LUX_EXPORTS_DIR` must be set; the rest
fall back to the code's defaults. `lux initialize` writes them for a new
installation.
