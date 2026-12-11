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

These matter more than the counts, because each means real exposure exceeds 167.

### 1. The Go numbers are an undercount

The scan measured `stdlib` as 1.24.5 — the Go on the machine that ran it, not the
Go that builds the artifact. `product-service/Dockerfile` used `golang:1.21-alpine`
and `go.mod` declared `go 1.21`. What ships is older than what was scored, so the
67 stdlib findings are a floor. Re-scan inside the build image to get a true number.

### 2. user-service is nearly invisible

`requirements.txt` declares rather than locks, so the default scan refused it.
Re-running with `--declared` found 2 findings on `protobuf 4.25.1`, but that run
exited 5: with no virtualenv present, pip could not resolve the dependency tree, so
only the 3 direct pins were checked. Everything transitive under grpcio is unmeasured.

### 3. Base images are out of scope

`sca` reads application manifests, not OS packages. Nothing has been assessed for
`alpine:3.19`, `node:20-alpine` or `python:3.12-slim`. Node 20 also appears past EOL
and should be confirmed. Use `tuxcarectl image` once the services build again.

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

### Wave 3 — user-service (Python)

The uuid item moved into Wave 2, so only the Python work remains.

`protobuf 4.25.1` needs ≥ 5.29.6, but `grpcio-tools==1.60.0` pins `protobuf<5`, so
grpcio and grpcio-tools must move together. Add a real lockfile at the same time:
until one exists, the default scan refuses this service and only its 3 direct pins
are ever checked. Everything transitive under grpcio is still unmeasured.

## Status

| Wave | Scope | Findings | State |
| --- | --- | ---: | --- |
| 1 | product-service (Go) | 101 → 0 | done |
| 2 | api-gateway, cart-service, order-service (npm) | 66 → 0 | done |
| 3 | user-service (Python) | 2+ → — | open |

A full-repo `tuxcarectl sca` now returns **0 findings** across 291 components. The
only outstanding refusal is `user-service/requirements.txt`.

## Keeping it closed

- Add `tuxcarectl check --fail-on high` to CI so new highs cannot land.
- Run the Go scan inside the build image, not on the runner, or stdlib stays mis-scored.
- Commit a Python lockfile and re-scan user-service properly.
- Scan the four base images with `tuxcarectl image` and set a rebuild cadence.
