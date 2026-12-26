# InfluxDB v3.12.3 — ReadyStack release `v3.12.3-CE-ubuntu24.04-r5`

Generated 2026-12-26 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/influxdb:v3.12.3-CE-ubuntu24.04-r5` (linux/amd64). Index digest `sha256:6405b4ab4eb4c42d35d2cadab66e678e15e563a80bba6a6f7194e8c4da9600ce` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:e308fa213e64b7253787e989bd8fdc603ef96e13d122e6ba588be1f26905953b` [`TARGET_DIGEST.txt`].
- **Upstream:** InfluxDB v3.12.3 built from source at `v3.12.3` of https://github.com/influxdata/influxdb (the Python UDF runtime (datafusion_udf_wasm_python, an x86_64 ELF) is InfluxData's prebuilt release from github.com/influxdata/datafusion-udf-wasm, downloaded by the vendor stage and checked against the sha256 upstream pins in core/iox_query_udf/build.rs, as upstream's own build does) — upstream notes: https://github.com/influxdata/influxdb/releases/tag/v3.12.3 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `influxdb3`.
- **Build:** `source-rebuild-rust`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v3.12.3-CE-ubuntu24.04-r4`.

## What changed in this release

- Upstream version unchanged (v3.12.3); ReadyStack rebuild.
- InfluxDB v3.12.3 is unchanged from the release this supersedes (v3.12.3-CE-ubuntu24.04-r4); this release rebuilds it. Changes: libc-bin moves from 2.39-0ubuntu8.12 to 2.39-0ubuntu8.14 (CVE-2026-100290, CVE-2026-115819, CVE-2026-121758, CVE-2026-124024, ...); libc6 moves from 2.39-0ubuntu8.12 to 2.39-0ubuntu8.14 (CVE-2026-100290, CVE-2026-115819, CVE-2026-121758, CVE-2026-124024, ...); login moves from 1:4.13+dfsg1-4ubuntu3.2 to 1:4.13+dfsg1-4ubuntu3.4 (CVE-2026-150246); passwd moves from 1:4.13+dfsg1-4ubuntu3.2 to 1:4.13+dfsg1-4ubuntu3.4 (CVE-2026-150246); perl-base moves from 5.38.2-3.2ubuntu0.7 to 5.38.2-3.2ubuntu0.9 (CVE-2026-139841, CVE-2026-139842, CVE-2026-139843, CVE-2026-139845, ...); libexpat1 moves from 2.6.1-2ubuntu0.8 to 2.6.1-2ubuntu0.10 (CVE-2026-141595, CVE-2026-141596, USN-9925-1); gcc-14-base moves from 14.2.0-4ubuntu2~24.04.1 to 14.2.0-4ubuntu2~24.04.2 (CVE-2026-102010); libgcc-s1 moves from 14.2.0-4ubuntu2~24.04.1 to 14.2.0-4ubuntu2~24.04.2 (CVE-2026-102010); libstdc++6 moves from 14.2.0-4ubuntu2~24.04.1 to 14.2.0-4ubuntu2~24.04.2 (CVE-2026-102010). Settings, ports and data volumes are those of v3.12.3-CE-ubuntu24.04-r4: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-26)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `influxdb3` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/influxdb:v3.12.3-CE-ubuntu24.04-r5` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** Every request except /health and /api/v1/health needs a token. The operator token is created on first start and stored in plain text in /var/lib/influxdb3/admin-token.json inside the data volume, so anyone who can read the volume or its backups, or run docker exec, can read it: treat the volume and its backups as secrets.
- **Before exposing this service:** Traffic is plain HTTP unless you set INFLUXDB3_TLS_CERT and INFLUXDB3_TLS_KEY; a token crosses the network in clear text without TLS.
- **Before exposing this service:** INFLUXDB3_WITHOUT_AUTH=true removes authentication entirely; do not use it on a reachable port.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:e308fa213e64b7253787e989bd8fdc603ef96e13d122e6ba588be1f26905953b`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 1 of 1 use cases passed (2 authored, 1 kept in the suite; 1 not exercised, see below) against the running image [`docs/validation/test-results.json`].
- The only case is `GET /health` (200); the suite checks nothing else.
- 1 further authored check was not exercised and is not counted above: it needed credentials the build's check does not have (listed under Not exercised in `docs/validation/FAILED_TESTS.md`).

## Known issues

- **medium** (upstream): Secret written in plain text or to the log by default [`RSD-influxdb-3614c8f9f8`]

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/influxdb:v3.12.3-CE-ubuntu24.04-r5
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

