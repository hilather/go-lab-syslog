# Changelog

## [Unreleased]

## [1.0.0-rc.4] - 2026-12-07

Go toolchain go1.26.11 since `v1.0.0-rc.3`. Mira review of
UI-001 still gates `v1.0.0`, not this RC.

### Changed

- Go toolchain 1.26.10 → 1.26.11 (`go.mod` toolchain, CI `GO_VERSION`, Dockerfile `golang:1.26.11-alpine`); go1.26.11 includes security fixes to cgo, the go command, the compiler, the linker and net/http.

## [1.0.0-rc.3] - 2026-10-26

Go toolchain go1.26.10 (GO-2026-6809) since `v1.0.0-rc.2`. Mira review of
UI-001 still gates `v1.0.0`, not this RC.

### Changed

- Go toolchain 1.26.9 → 1.26.10 (`go.mod` toolchain, CI `GO_VERSION`, Dockerfile `golang:1.26.10-alpine`); 1.26.9 lacks the crypto/x509 fix for GO-2026-6809.

## [1.0.0-rc.2] - 2026-10-19

Security and toolchain fixes since `v1.0.0-rc.1`. Mira review of
UI-001 still gates `v1.0.0`, not this RC.

### Changed

- Go toolchain pinned to go1.26.9 (go.mod `toolchain`, CI `GO_VERSION`, Dockerfile); 1.26.0–1.26.8 lack current stdlib security fixes (GO-2026-6603..6617).
- Web development dependency `source-map-js` updates from 1.2.1 to 1.2.2 (GHSA-68fv-2mgg-jv7q, high: event-loop denial of service through indexed source-map section offsets). Lockfile only; the built web assets are byte-identical.

### Fixed

- `labsyslog mcp-stdio` re-authenticates the bearer read from
  `--token-file` at process start on every tool and resource call.
  Rotating that secret under the same token id revokes the process.
  Removing the id is `unauthorized`. Demoting the role uses the live
  scopes.
- REST `changes:plan`, `changes:apply`, `state:reset`, `messages:clear`,
  and `messages:wait` reject a second JSON value before the operation.
  Reset and clear still accept an empty body or one JSON value and
  ignore that value. `state:validate` already rejected trailing JSON.
- `GET /v1/events/stream` closes when the cookie session is gone or the
  bearer no longer grants `syslog.read`. Heartbeats and store events are
  both checks. Deleting a cookie session, evicting one when the session
  table is full, or replacing the verifier wakes an idle stream to
  recheck right away, instead of waiting for the next heartbeat. Idle
  and absolute session timeouts are noticed lazily: the stream wakes
  when another session request finds the expired session, and
  otherwise closes at its next heartbeat, up to 15 seconds later. The
  stream does not slide the session idle timer.
- Reset that changes the effective management address, including
  turning management on or off, returns `validation_failed` before it
  listens. The snapshot, store, sessions, and idempotency map stay,
  and the HTTP listener from process start keeps serving. UDP and TCP
  are not closed or listened again on that refusal. Moving management
  requires a process restart. A stable `--management-listen`, including
  `off`, still wins over the YAML address. When that management address
  is unchanged, reset still swaps and wipes. A UDP or TCP socket whose
  effective address is unchanged stays bound. That plane listens again
  when its effective address changes or it is turned on, and it is
  closed when it is turned off.
- `POST /v1/session` and `GET /v1/session` send `Cache-Control: no-store`,
  the same as logout.
- Successful apply keeps at most 128 idempotency records and drops the
  oldest completed record. Reset still clears the map. A dropped key
  whose request carries the original expectedRevision fails with
  `revision_mismatch` and is not applied. A request whose
  expectedRevision equals the live revision is applied as a new apply.
  Retaining every key would be unbounded.
- Raise `golang.org/x/sys` from v0.41.0 to v0.47.0, past advisory
  GO-2026-5024 (fixed in v0.44.0). govulncheck found it in a required
  module only; no LabSyslog code path called it.

## [1.0.0-rc.1] - 2026-09-05

First tagged release. Mira review of UI-001 can follow; it still
gates `v1.0.0`, not this RC.

### Fixed

- Stack-assembly keep-both left duplicate Makefile recipes so
  `test-parity`, `test-container`, and `security-scan` still hit the
  fail-closed placeholder, and collapsed
  `scripts/generatejsonschema/main_test.go` so `go fmt` / `go vet`
  could not parse it.
- CI workflow merge of DEP-001 / MCP-001 / UI-001 jobs: required
  checks are format, lint, unit, race, fuzz-smoke, documentation,
  changelog, generated, config-compat, import-fence, security-scan,
  container-test, parity, and web (no conflict markers).
- MCP `syslog_state_validate` / `syslog_change_plan` / `syslog_change_apply`
  input schemas treat `document`/`candidate` as objects and
  `Duration`/`ByteSize` as strings (`"60s"`, `"256MiB"`), matching REST.
  `api/mcp/v1.json` now embeds those generated `inputSchemas`.
- Health probes `GET /v1/health/live` and `GET /v1/health/ready` are
  exempt from management RPS and maxConcurrent so a parked wait or SSE
  client cannot 429 the DEP-001 healthcheck. Handler 404s keep their
  problem `detail` (a missing message is `"message not found"`, not
  `"no such route"`).

### Added

- GA hardening (GA-001): committed fuzz corpora under
  `testdata/corpus/{syslogwire,syslogframing}` seed `FuzzParse` and
  `FuzzNext`; soak test drives 10k UDP/s for 60s on a test bind and
  asserts store caps hold, `truncated` stays false, and the UDP loop
  does not leak goroutines. Release notes live at
  [docs/releases/v1.0.0-rc.1.md](docs/releases/v1.0.0-rc.1.md).
  Known limitations list TLS/RELP/persistence/HA/OAuth/NAT and that
  `truncated` is always false. Import-fence Dial AST and
  forbidden-module AST stay required CI (`import-fence` job plus
  `internal/testutil/fence_test.go`). Mira review of UI-001 is still
  required before tagging v1.0.0
  ([docs/reviews/mira-ui-001.md](docs/reviews/mira-ui-001.md) is a
  placeholder, not an approval). TLS-001 is not in this release.
- Integration-lab BOM (SWAP-001): in-repo examples the integrator copies
  after the first `v*` tag. `examples/labsyslog.yaml` is the lab overlay
  (container `:514`, `allowLegacyClients: true`, lab CIDRs).
  `examples/labinfo/services-labsyslog.yaml` is the catalog fragment
  (id `labsyslog` from day one).
  `examples/mcpjungle/servers/labsyslog.json` registers Streamable HTTP
  at `http://labsyslog:8088/mcp`. `docs/13-integration-lab-swap.md`
  compose adds `cap_add: [NET_BIND_SERVICE]` whenever the container
  process binds `:514`, including host 10514→514 (C17). Management env
  is `LABSYSLOG_REST_PORT` (C24). Smoke recipe uses
  `syslog_messages_wait`. Does not own `examples/compose.smoke.yaml`.
  The integrator vendor pin is a follow-on after the first tag; this
  repo does not change `mcp-integration-lab` or `vendor.go`.
- Streamable HTTP MCP adapter and REST parity (MCP-001): `POST /mcp` on the
  management listener, protocol `2026-07-28`, official SDK v1.7.0 only on
  `internal/control/mcp`. Tools are the frozen `syslog_*` table; resources
  are `labsyslog://` GET twins. Bearer only (cookies rejected).
  `allowLegacyClients` defaults false; lab overlay and
  `testdata/mcp/jungle-overlay.yaml` set true for MCPJungle 0.4.6.
  `labsyslog mcp-stdio --config --token-file` is the developer adapter.
  Wait timeout and wipe return `wait_timeout` / `store_wiped`.
  `make test-parity` is real work; `make generate` writes `api/mcp/v1.json`.
- CLI, scratch image, and compose smoke (DEP-001): UID `65532:65532`
  scratch image (`Dockerfile`) with exec-form HEALTHCHECK
  `/labsyslog healthcheck --url=http://127.0.0.1:8088/v1/health/ready`
  and CMD `serve --config=/etc/labsyslog/config.yaml
  --management-listen=:8088`. `examples/compose.smoke.yaml` binds
  `127.0.0.1:1514` UDP+TCP and `127.0.0.1:18088:8088` with
  `cap_drop: ALL` and no `NET_BIND_SERVICE` (C17). The `:1514`
  overlay is `testdata/container/config.yaml`.
  `scripts/test-container.sh` mints `testdata/container/token`
  (≥32 bytes) and drives `docker compose -f
  examples/compose.smoke.yaml up --build`, then sends
  `Authorization: Bearer` on `POST /v1/messages:wait` and
  `POST /v1/state:reset`. `make test-container` and
  `make security-scan` (`go vet` + `govulncheck`; not a product
  module) are real work. `labsyslog send` is forbidden in
  production packages.
- Operator SPA (UI-001): Vite + React + TypeScript console under `web/`
  (Node 22.14.0), embedded with `go:embed` in `internal/web` and wired
  from `cmd/labsyslog` (rest does not import web). Session login
  exchanges a bearer for `labsyslog_session`; mutations send
  `X-LabSyslog-CSRF` from memory (tokens never in `localStorage`).
  Pages: live tail/list, message detail (`textContent` only), status,
  filters view (enable/disable via `replaceFilters` plan/apply), audit,
  gated reset and clear. SSE `/v1/events/stream` with poll fallback.
  `spec.ui.enabled: false` does not serve the SPA. Facility chips use
  docs/02 keywords (`console`/`cron2`, not `alert`/`clock`).
  `make web-test` and `make web-build` are real; `make verify-web-dist`
  fails if the committed embed is stale. Mira review is required before v1.0.0
  ([docs/reviews/mira-ui-001.md](docs/reviews/mira-ui-001.md)); it is
  not a merge gate for this PR.
- Auth, CSRF, and audit (SEC-001): `spec.auth.mode` is bearer only.
  Tokens ≥32 bytes are compared as SHA-256 digests in constant time.
  Roles expand to scopes (`administrator` all four, `reader`
  `syslog.read`). REST requires bearer or `labsyslog_session` plus
  `X-LabSyslog-CSRF` on cookie mutations. Health live/ready stay
  unauthenticated; `GET /v1/metrics` is 404 when `publicPath` is
  false. `allowedOrigins` is exact: empty is loopback only, a
  non-empty list is exactly those origins (loopback is not unioned);
  `OPTIONS` and a non-allowed Origin are `403 origin_not_allowed`. Audit ring
  records plan/apply/reset/delete/clear (`id`, `at`, `actor`,
  `operation`, `reason`, `revision`) and wipes with the store on
  reset. MCP is not present; `internal/auth.Verifier` is shared for
  MCP-001.
- Observability (OBS-001): JSON slog (`spec.observability.logLevel`),
  hand-rolled OpenMetrics at `GET /v1/metrics` when `publicPath` is true
  (404 even with auth when false; no `metrics.listen`, no
  `github.com/prometheus/*`). Every `docs/09` series is emitted, plus
  `labsyslog_store_rejected_total`, `labsyslog_wait_timeouts_total`,
  `labsyslog_apply_total{result}`, and `labsyslog_http_requests_total{code,route}`.
  Ready is D27 (false if UDP bind failed when UDP is enabled); live is 200
  as soon as the process is running. `labsyslog healthcheck --url=` probes
  `GET /v1/health/ready`. `make generate` writes `api/metrics/v1alpha1.json`.
  reset. MCP is bearer-only on the same `internal/auth.Verifier`.
- REST `/v1` adapter and OpenAPI (API-001): `internal/control/rest` mounts
  on the serve process management listener. Frozen table routes plus
  REST_ONLY health, session exchange, metrics placeholder, and SSE
  `GET /v1/events/stream`. Errors are `application/problem+json` with
  `type: https://labsyslog.dev/errors/{code}`. Wait timeout is `504
  wait_timeout`; wipe during wait is `409 store_wiped`. Snapshot-backed
  `bodyLimit` is `413 payload_too_large`; RPS/burst/maxConcurrent is
  `429 rate_limited`. List cursors are process-local HMAC.
  `make generate` writes `api/openapi/v1.json`, `api/errors/v1.json`,
  and `api/capabilities/v1.json`.
- Snapshot, plan, apply, and reset (STA-001 / APP-001): `app.Service`
  compiles an immutable `Snapshot` behind `atomic.Pointer`, with
  `Validate` / `Plan` / `Apply` / `Export` / `Reset` and no `net/http`.
  Live operations are exactly the docs/04 closed set
  (`replaceStoreCaps`, `replaceFilters`, `replaceAdmission`,
  `replaceSyslogParse` including `maxMessageBytes`, `replaceBehavior`,
  `replaceObservability` `logLevel` only). Unspecified fields are
  reset-only (`immutable_field`). Apply uses `expectedRevision` and
  Idempotency-Key. Reset rereads bootstrap, wipes store and audit, and
  never writes the file; listen flags overlay on serve and reset.
  `labsyslog serve` constructs `app.Service`, binds from the snapshot,
  and pushes live fields into FIL's Admission/Classifier/Behavior and
  store caps without replacing the insert Handler. Missing token files
  fail closed only when management is bound. Capability table seeded.
- Admission, filters, and M1 serve glue (FIL-001): CIDR `allowClientCidrs`
  (IPv4-mapped unmapped) and `maxDatagramsPerSec` / `maxDatagramsPerIP`
  rate caps are the first policy gate after size/framing. Miss is silent
  ignore (UDP) or close (TCP); nothing is stored. First-match
  `spec.filters[]` (`name` + `action.mode`/`tag`) run in
  `internal/syslogserver`; unmatched = capture (ADR 0009). `tag` writes
  `Message.Tags`. `spec.syslog.behavior.mode` is applied after admission
  and before parse. `labsyslog serve` installs `store.Store` as the
  ingest Handler so a localhost UDP 3164 and TCP 5424 datagram are
  stored with `--management-listen=off`. Spec-direct load is replaced
  by `app.Service` in STA-001.
- TCP sink (TCP-001): `internal/syslogframing` RFC 6587 splitter and
  `internal/syslogserver` Listen/Accept path. Frozen framing names are
  `auto`, `octet-counting`, and `non-transparent` (not `octet`/`newline`).
  `auto` is sticky per session (DIGIT+ SP → octet-counting, else
  non-transparent; later disagreement closes with no partial store).
  Complete SYSLOG-MSG frames (LF/NUL trailers stripped, optional CR before
  LF) enter the same ingest order as UDP. Octet MSG-LEN > `maxMessageBytes`
  closes the session; non-transparent oversize drops the frame.
  `tcpIdleTimeout` default `2m`. Session/per-IP caps are constants until
  FIL-001. `labsyslog serve --syslog-tcp-listen ADDR`. No TLS, no RELP,
  no Dial. Store-as-Handler wiring is FIL-001.
- UDP sink (UDP-001): `internal/syslogserver` RFC 5426 `ListenPacket`
  path and ingest pipeline (size/framing → admission → behavior → parse →
  classify → `Handler.Insert`) with stub allow-all admission, `accept`
  behavior, and capture-all classifier. Parse runs inside the pipeline via
  `syslogwire`. Oversize, empty, and (when `bestEffort` is false) unparseable
  datagrams are dropped with a metric and are not stored; `truncated` stays
  false. Drop reasons on `labsyslog_messages_dropped_total` include
  `empty` and `unparseable`. `labsyslog serve --config FILE
  --syslog-udp-listen ADDR --management-listen=off` binds UDP without a
  management plane. TCP listen and store-as-Handler wiring are later waves.
- Bounded ephemeral message store (STORE-001): `internal/store` ULID
  inbox with caps (`evict_oldest` / `reject`), list/wait AND filters,
  wait (existing/inserted/timeout/wipe), wipe, generation, and
  `rawRetain`. `github.com/oklog/ulid/v2` is the frozen ID generator
  (time-sortable; the Go standard library has no ULID). Insert reject
  does not close TCP (C18); the store returns `store_full` and the
  caller discards the frame. Wait helpers live in `internal/syslogtest`.
  management plane.
- First-party RFC 3164 and RFC 5424 codec (WIRE-001): `internal/syslogwire`
  parse/serialize into `model.Parsed` with `parseWarning` tokens
  (`missing_pri`, `utf8_bom`, `no_parser`, `rfc5424_disabled`,
  `unknown_facility`). Golden packets live under `testdata/packets/`.
  `make test-fuzz-smoke` runs a short `FuzzParse` of the parser.
- Domain model and fail-closed YAML (CFG-001): `labsyslog.dev/v1alpha1`
  types (`Document`/`Spec`/`Message`/`Parsed`), KnownFields decode,
  reserved-key reject, canonical YAML revision (`sha256:`), and
  `labsyslog validate` / `canonicalize`. JSON Schema is generated at
  `api/jsonschema/labsyslog.dev.v1alpha1.json`. `gopkg.in/yaml.v3` is
  the YAML decoder (the Go standard library has no `encoding/yaml`;
  this is the LabMail/LabNTP family dialect).
- Repository foundation (FND-001): Go module `github.com/hilather/go-lab-syslog`
  (Go 1.26), Apache-2.0 LICENSE, stub CLI (`labsyslog version` / `help`),
  Makefile, GitHub Actions CI, import-fence tests, and test helpers.
- Numbered design pack, ADRs, program board, and wave files promoted to
  repository root as the living source of truth.
- ADRs 0001–0012 accepted. ADR 0011 (no outbound forward) is Accepted;
  it is not reserved-unused.
- Family evaluation of every mcp-integration-lab member.
- Program board and wave implementation notes FND-001 through TLS-001.

`make generate`, `make verify-generated`, `make test-config-compat`,
`make test-fuzz-smoke`, `make test-container`, `make test-parity`,
`make security-scan`, `make web-test`, and `make web-build` are
implemented. Remaining placeholder Make targets fail closed (`exit 1`).
Default CI runs format, lint, unit, race, fuzz-smoke, docs, changelog,
generated, config-compat, import-fence, parity, security-scan,
container-test, and web.
Tagged `v1.0.0-rc.1`. Do not tag `v1.0.0` until Mira review of UI-001
is recorded. The integrator vendor pin is a follow-on after this tag.
