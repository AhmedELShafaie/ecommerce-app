# Dependency Remediation Plan

Source: `tuxcarectl sca` (v0.1.110), scan `8796093051477`, catalogue `2026-12-11`,
against `ecommerce-app @ 8857b91`.

Shareable summary: https://claude.ai/artifact/Xi9YEHjZBDHNCeQtmiguB7

## Summary

**167 finding instances = 119 unique CVEs** across 14 packages. Every one has an
upstream fix. The instance count is inflated because the three Node services share
a dependency tree: one `protobufjs` CVE counts three times.

| Severity | Unique CVEs |
| --- | ---: |
| Critical | 7 |
| High | 56 |
| Medium | 51 |
| Low | 5 |
| **Total** | **119** |

### By service

| Service | Stack | Findings | Crit | High | Med | Low |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| product-service | Go | 101 | 7 | 47 | 44 | 3 |
| api-gateway | npm | 27 | 2 | 13 | 10 | 2 |
| order-service | npm | 20 | 1 | 11 | 6 | 2 |
| cart-service | npm | 19 | 1 | 10 | 6 | 2 |
| user-service | Python | 2 | 0 | 1 | 1 | 0 |

`user-service` is excluded from the default scan and was measured separately with
`--declared`. Its 2 findings are a floor, not a total (see Blind spot 2).

## The 14 packages

Target = lowest version that clears every finding against that package. Only 59 of
167 findings have a fix on their current version line; the rest need the minor or
major moves below.

| Package | Current | Target | Findings | Move | Where |
| --- | --- | --- | ---: | --- | --- |
| Go stdlib | 1.24.5 | 1.27.5 | 67 | toolchain | product-service |
| protobufjs | 7.5.4 | 7.6.6 | 42 | minor | all 3 npm |
| golang.org/x/net | 0.22.0 | 0.64.0 | 23 | minor | product-service |
| @grpc/grpc-js | 1.14.3 | 1.14.7 | 12 | patch | all 3 npm |
| google.golang.org/grpc | 1.64.0 | 1.83.2 | 6 | minor | product-service |
| qs | 6.14.1 | 6.16.3 | 4 | lockfile | api-gateway |
| @protobufjs/utf8 | 1.1.0 | 1.1.2 | 3 | patch | all 3 npm |
| golang.org/x/mod | 0.14.0 | 0.42.0 | 2 | minor | product-service |
| golang.org/x/text | 0.14.0 | 0.44.0 | 2 | minor | product-service |
| body-parser | 1.20.4 | 1.20.9 | 2 | via express | api-gateway |
| proxy-addr | 2.0.7 | 2.0.8 | 1 | via express | api-gateway |
| path-to-regexp | 0.1.12 | 0.1.13 | 1 | via express | api-gateway |
| golang.org/x/sys | 0.18.0 | 0.50.0 | 1 | minor | product-service |
| uuid | 9.0.1 | 11.1.1 | 1 | **MAJOR** | order-service |

## The 7 criticals

| CVE | CVSS | Package | Summary |
| --- | ---: | --- | --- |
| CVE-2025-68121 | 10.0 | Go stdlib | TLS session resumption succeeds against mutated ClientCAs/RootCAs |
| CVE-2026-41242 | 9.8 | protobufjs | Arbitrary code injection when compiling protobuf definitions |
| CVE-2026-56857 | 9.8 | Go stdlib | `Root.Mkdir` escapes the root via a Windows junction |
| CVE-2026-39821 | 9.6 | x/net, stdlib | `ToASCII`/`ToUnicode` accept Punycode decoding to an ASCII label |
| CVE-2026-33186 | 9.1 | grpc-go | Authorization bypass from improper input validation |
| CVE-2026-78663 | 9.1 | x/net, stdlib | HTTP/2 double flow-control refund on stream reset |
| CVE-2026-90711 | 9.1 | proxy-addr | Spoofable `req.ip` behind a trusted proxy in Express |

Five of the seven are in product-service and close with Wave 1.

## Blind spots in the scan itself

These mattered more than the counts. Two are now closed; one remains.

### 1. The Go numbers were an undercount — RESOLVED

The scan measured `stdlib` as 1.24.5 — the Go on the machine that ran it, not the Go
that built the artifact. `product-service/Dockerfile` used `golang:1.21-alpine` and
`go.mod` declared `go 1.21`, so what shipped was older than what was scored.

Wave 1 pinned both to 1.27.5. The scanner now reports the toolchain as `go1.27.5`,
matching the build image, so the stdlib number is finally truthful.

### 2. user-service was nearly invisible — RESOLVED

`requirements.txt` declared rather than locked, so the default scan refused it
outright; `--declared` reached only its 3 direct pins and exited 5 because pip could
not resolve a tree without an environment.

Wave 3 fixed the cause rather than the symptom. The service now resolves fully, with
no refusals, by either route — see that section for the detail.

### 3. Base images are out of scope — STILL OPEN

`sca` reads application manifests, not OS packages. Nothing has been assessed for
`python:3.12-slim`, `node:20-alpine`, `alpine:3.19` or the new `golang:1.27.5-alpine`.
Node 20 also appears past EOL and should be confirmed. Use `tuxcarectl image`.

This is the one real gap left. A clean `sca` result does **not** mean the images are
clean.

## Plan

`tuxcarectl fix --dry-run` resolved the Go side but left all 9 npm packages
untouched: `node_modules` is absent in all three Node services, so npm could not say
which file moves each package (`code: no_file`). That dictates the ordering.

### Wave 1 — product-service — DONE (101 → 0)

Applied on branch `security/sca-remediation-wave1`.

| Change | From | To |
| --- | --- | --- |
| `Dockerfile` builder | `golang:1.21-alpine` | `golang:1.27.5-alpine` |
| `go.mod` directive | `go 1.21` | `go 1.27.5` |
| golang.org/x/net | 0.22.0 | 0.64.0 |
| google.golang.org/grpc | 1.64.0 | 1.83.2 |
| golang.org/x/mod | 0.14.0 | 0.42.0 |
| golang.org/x/text | 0.14.0 | 0.44.0 |
| golang.org/x/sys | 0.18.0 | 0.50.0 |
| golang.org/x/tools | 0.15.0 | 0.52.0 |
| google.golang.org/protobuf | 1.34.0 | 1.36.11 |
| genproto/googleapis/rpc | 20240318… | 20260526… |

Verification: `go build` clean, `go vet` clean, `go mod verify` passes,
`CGO_ENABLED=0` static build reproduces the Dockerfile step.
Re-scan reports **0 findings** for product-service.

Two deviations from the original target, both found during execution:

- **Go 1.26.12 was not enough.** After moving to 1.26.12 the scan surfaced
  `CVE-2026-97050` (medium), which does *not* affect 1.24.5 — it is a regression
  introduced in the 1.26 line, fixed only in 1.27.5. The toolchain went to 1.27.5,
  the current stable, which clears every stdlib finding.
- **grpc 1.83.1 was not enough.** `fix` targeted the lowest version covering the
  advisories it knew; a newer one requires 1.83.2. Bumped and re-verified.

`go test ./...` reports **no test files** in product-service. Nothing was validated
behaviourally — worth adding before this reaches production.

### Wave 2 — the three Node services — DONE (66 → 0)

Applied on branch `security/sca-remediation-wave2`.

| Package | From | To | Services |
| --- | --- | --- | --- |
| protobufjs | 7.5.4 | 7.6.6 | all 3 |
| @grpc/grpc-js | 1.14.3 | 1.14.7 | all 3 |
| @protobufjs/utf8 | 1.1.0 | 1.1.2 | all 3 |
| body-parser | 1.20.4 | 1.20.9 | api-gateway |
| qs | 6.14.1 | 6.16.3 | api-gateway |
| proxy-addr | 2.0.7 | 2.0.8 | api-gateway |
| path-to-regexp | 0.1.12 | 0.1.13 | api-gateway |
| uuid | 9.0.1 | 11.1.1 | order-service |

Smaller transitive moves rode along: `@protobufjs/codegen`, `eventemitter`,
`fetch`, `es-object-atoms`, `hasown`, `object-inspect`, `side-channel`,
`side-channel-list`. `@protobufjs/inquire` was dropped entirely.

Verification: a baseline `npm run build` was captured for all three services
*before* any change (all clean), so post-upgrade results are comparable. All three
still build clean. Re-scan reports **0 findings** across all three.

Two things differed from plan:

- **Express was never bumped.** `fix` moved `qs`, `body-parser`, `proxy-addr` and
  `path-to-regexp` directly in the lockfile rather than pulling express 4.22.3.
  Same outcome, smaller blast radius — express itself is untouched.
- **uuid 9 → 11 landed here, not in Wave 3.** With `node_modules` present, `fix`
  could edit `package.json` and took the major. Because order-service has no tests,
  it was verified by hand: `require('uuid').v4()` returns a valid v4 UUID under
  CommonJS, and `tsc` compiles. `@types/uuid@9` was then removed — uuid v11 bundles
  its own types and the stale stub could shadow them. The build stays clean without it.

### Wave 3 — user-service — DONE (2 → 0, and now actually scannable)

Applied on branch `security/sca-remediation-wave3`.

| Package | From | To |
| --- | --- | --- |
| grpcio | 1.60.0 | 1.86.0 |
| grpcio-tools | 1.60.0 | 1.86.0 |
| protobuf | 4.25.1 | 7.37.0 |
| typing-extensions | (untracked) | 4.16.0 |

`grpcio-tools==1.60.0` pinned `protobuf<5`, which blocked both fixes, so all three
had to move together. protobuf went to 7.37.0 — the version `grpcio-tools 1.86.0`
resolves to, and well past the 5.29.6 floor the CVEs required. The gRPC stubs in
`generated/` were regenerated with the new compiler, since they are committed and
were built by the old one.

**Making the service scannable.** The real problem was that nothing could resolve its
dependency tree. The fix is the standard pip-tools layout:

- `requirements.in` — the three direct dependencies, with the security floors recorded
  as comments explaining *why* each minimum exists.
- `requirements.txt` — compiled from it with `uv pip compile --generate-hashes`,
  pinning all four packages across 132 hashes.
- `Dockerfile` now installs with `--require-hashes`, so the image can only ever get
  the audited artefacts.

One finding worth recording: **tuxcarectl reads a requirements file only when the
name ends in `.txt`.** A `requirements.lock` was generated first and the scanner
refused it outright ("Rye wrote this lockfile"). Hence the compiled file keeps the
`.txt` name rather than a `.lock` suffix.

The service now scans two ways, both complete and both reporting 0 findings:

| Route | Components seen |
| --- | --- |
| venv present (local dev) | 4 |
| `--declared`, no venv (CI) | 4 |

Before this change those numbers were "refused" and "3, partial". The earlier claim
that a large transitive tree sat unmeasured turned out to be overstated — the whole
tree is four packages — but it genuinely was unmeasured until now.

**Verification.** user-service has no tests either, so it was checked by hand with a
live gRPC round trip against the running server: `CreateUser`, `GetUser`, `ListUsers`,
plus the duplicate-email path returning `ALREADY_EXISTS` and the missing-id path
returning `NOT_FOUND`. All five passed against a clean hash-verified install. The
tracked `users.db` was backed up and restored, so it is unchanged.

## Status

| Wave | Scope | Findings | State |
| --- | --- | ---: | --- |
| 1 | product-service (Go) | 101 → 0 | done |
| 2 | api-gateway, cart-service, order-service (npm) | 66 → 0 | done |
| 3 | user-service (Python) | 2 → 0 | done |

A full-repo `tuxcarectl sca` returns **0 findings across 295 components, with no
refusals**. All five services are read: three npm lockfiles, one Go module and, for
the first time, the Python service.

Read that number honestly. It means everything the scanner can see is clean. It does
not cover container base images (blind spot 3), and `product-service` and
`user-service` still have no test suite — their upgrades were verified by build, vet
and hand-run smoke tests, not by tests the repo owns.

## Keeping it closed

- Add `tuxcarectl check --fail-on high` to CI so new highs cannot land.
- Create the venv (or run `--declared`) before scanning user-service in CI; without
  one the scanner silently refuses the whole service.
- Recompile `requirements.txt` from `requirements.in` rather than editing it by hand,
  or the hashes and the pins drift apart.
- Scan the four base images with `tuxcarectl image` and set a rebuild cadence. This
  is the last untouched surface.
- Add tests to product-service and user-service. Three dependency waves have now
  shipped against them with no behavioural safety net.
