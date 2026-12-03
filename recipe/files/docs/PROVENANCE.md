# Provenance — InfluxDB (`v3.12.3-CE-ubuntu24.04-r3`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/influxdata/influxdb
- Revision built: `v3.12.3` (commit `51f4ac865b8670e0d3555ae992639ec05ecc334e`)
- Source tree: `88eb9ac86d13b38db10cc49087d3b65c14f5019d477a1747a9ab3a40f6f8cb87` over 1857 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-rust`; base image `ubuntu:24.04`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- Not compiled here, shipped as upstream's prebuilt files: the Python UDF runtime (datafusion_udf_wasm_python, an x86_64 ELF) is InfluxData's prebuilt release from github.com/influxdata/datafusion-udf-wasm, downloaded by the vendor stage and checked against the sha256 upstream pins in core/iox_query_udf/build.rs, as upstream's own build does
- SOURCE_DATE_EPOCH: `1796190728` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/influxdb:v3.12.3-CE-ubuntu24.04-r3` — index digest `sha256:c5f6fa3de745d6ba34d292a6323272054bf8f15fc23254d3109b4cc93b572a30` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:1bd7a76fec1f2bf88595f420c29fc0efaaa1fc79a4c24a9a70cea632cbf99f7a` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/influxdb:v3.12.3-CE-ubuntu24.04-r3`

## Pinned inputs, and why

- 18 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 4, image digests 2, language runtimes and toolchains 1, dependency versions readystack sets 2, pins in the kit's dockerfiles 4, readystack's build engine 1, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-influxdb-v3.12.3-CE-ubuntu24.04-r3.trail.json`, published beside this archive and signed with the release key (`ReadyStack-influxdb-v3.12.3-CE-ubuntu24.04-r3.trail.json.sigstore`), and readable at https://readystack.dev/products/influxdb/trail/v3.12.3-CE-ubuntu24.04-r3.

