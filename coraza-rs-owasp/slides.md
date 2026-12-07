<!-- .slide: class="center" -->

# coraza-rs

### OWASP Coraza, in Rust

<p class="muted">Progress report for the Coraza maintainers · December 2026</p>

Note:
Goal: show what was done, not convince anyone. Every number has its source in these notes.

---

## Disclaimer: how this was built

| | Who |
| --- | --- |
| **What** we convert | Us |
| **Why** we convert it | Us |
| **How**: writing the code | AI agents |

- We reviewed parts; most review was **AI review loops**
- What we trust: tests, parity checks, fuzzing, benchmarks

Note:
- We chose the scope and the reasons; the code conversion itself was driven by AI.
- Humans reviewed some changes. Most review ran as loops of separate AI agents, each with a fresh context,
  checking correctness, security and performance, repeated until they approved.
- So confidence does not come from line-by-line human review. It comes from the gates shown later:
  go-ftw with CRS, Go profile replays, the parity differential against libinjection C and Go, fuzzing, the coverage gate and paired benchmarks.
- Treat the numbers in this deck with that in mind, and please challenge them.

---

## What this is

- A Rust implementation **based on** Coraza
- Not the upstream Go project
- Attribution and Apache-2.0 notice kept
- Pre-1.0

Note:
- Source files keep the original Coraza attribution: Juan Pablo Tosso and the OWASP Coraza contributors.
- The engine port was authored by Alex Snaps, then integrated by Coraza Kubernetes Operator contributors, with authorship and history preserved.
- Public APIs still change between releases.
Sources: docs/coraza-import-history.md, README.md, coraza/README.md.

---

## Why we moved, and what we built

- **TinyGo** held us on an old Go, and so on an old Coraza
- Internally, we **need newer Go** versions
- A **memory leak** in the WASM module we could not fix in Go
- Long term: **Praxis**, our proxy, is written in Rust

| Crate | Role | Counterpart |
| --- | --- | --- |
| `coraza` | The engine | `corazawaf/coraza` |
| `libperfusion` | SQLi / XSS detection | `libinjection`, `libinjection-go` |
| `envoy-coraza` | Envoy filter | `coraza-proxy-wasm` |

<p class="muted">~115k lines of Rust · 411 commits since July 2026</p>

Note:
Why:
- TinyGo: building the Envoy Wasm module needed TinyGo, which supports only older Go releases; that also blocked Coraza library updates.
- Internal requirements ask for current Go versions, which the TinyGo build could not meet.
- The Wasm module leaked memory, and we could not fix it within the Go/TinyGo build.
- Praxis is our proxy, written in Rust; a Rust engine lets us integrate with it directly later.
- Today: wasm32-wasip1 Proxy-Wasm builds on Rust 1.99.1; references are current Go Coraza fixtures and CRS v4.31.0.
- Envoy dynamic modules come later in the deck.

What:
- envoy-coraza will probably be renamed.
- Rust lines, git-tracked, tests included: coraza 82,676; envoy-coraza 13,916; libperfusion 10,366; xtask 5,064; envoy-libperfusion 3,106.
- Also: envoy-libperfusion (SQLi/XSS-only filter), xtask, and harnesses ftw-runner, e2e, benchmarks/coraza.
- 411 commits since 2026-07-20, 6 contributors (main @ 85dd60b).

--

## Guardrails

- No `unsafe`, no `panic`, no `unwrap`
- Overflow checks on in release
- ≥ 90 % line coverage
- 10 fuzz targets

Note:
- Lints denied in the workspace Cargo.toml: unsafe_code, unwrap_used, expect_used, panic, indexing_slicing ("a WAF engine must not panic on attacker-controlled input").
- overflow-checks = true in the release profile, and a test fails if it is turned off.
- Coverage: line >= 90 %, region >= 80 %. Fuzz targets: 7 coraza, 3 libperfusion.
- Supply chain: cargo audit, cargo deny, Actions pinned by SHA, signed and signed-off commits. Source: docs/ci.md.

---

## libperfusion

libinjection, in Rust

```rust
libperfusion::sqli(b"1' OR '1'='1")   // Some("s&sos")
```

- No regex, **no allocation** while detecting
- Parity-checked against C and Go
- **1.8–3.6× faster** than libinjection C

<p class="muted">port/C time: 0.54–0.57× SQLi · 0.28–0.41× XSS</p>

Note:
- Parity gates: libinjection C 1b9f5f0 and libinjection-go v0.3.7, with every reviewed difference in a mismatch ledger.
- Source: libperfusion/README.md, docs/ci.md.
- Speed: docs/performance.md, "Current implementation after P3 optimizations". C revision 533a165, built with -O3.
- Sample inputs, single-threaded; not the Envoy adapter.

--

## Optimization work

| Workload | Before | After |
| --- | ---: | ---: |
| XSS URL at end, 1 MiB | 26.6 µs | 9.4 µs |
| SQLi attack at start, 1 MiB | 48.0 µs | 9.1 µs |
| XSS slash miss, 10 MiB | 8.44 ms | 3.89 ms |

<p class="muted">Linear scaling up to 10 MiB</p>

Note:
- Ranges: 26.6–26.9 → 9.4–9.5 µs (65 %); 48.0–48.1 → 9.1–9.5 µs (80–81 %); 8.44–8.72 → 3.89–3.95 ms (54–55 %).
- XSS miss families: log-log slope 1.00–1.01 up to 10 MiB. The old quadratic SQLi shape (slope ~1.97) is now close to linear (55.9 µs at 51,202 bytes).
- CPU frequency not locked: small differences are directional. Source: docs/performance.md.

---

## Engine coverage

| | Implemented |
| --- | ---: |
| Operators | 31 / 31 |
| Transformations | 32 / 32 |
| Actions | 30 / 33 |
| Variables | 87 / 110 |

<p class="muted">3 operators need a Cargo feature · <code>@geoLookup</code> is a stub, as in Go</p>

Note:
- Actions without effect: exec, initcol, expirevar.
- Directives 39/70 implemented (30 accepted without effect, 1 rejected); runtime controls 17/20; body processors 5/5; audit writers 4/4.
- Bodies: RAW, URLENCODED, JSON, XML, multipart. Audit formats: Native, JSON, JSONLegacy, OCSF. 6 host extension seams.
- Source: coraza/conformance/capability-manifest.json (generated from source; an unreviewed capability fails the check).

--

## Accepted, but no effect

| Name | coraza-rs | Go Coraza |
| --- | --- | --- |
| `exec` · `expirevar` · `initcol` | Accepted, no effect | Accepted, no effect |
| `@geoLookup` | Stub: always matches | Stub: always matches |
| `AUTH_TYPE` · `FULL_REQUEST` · `IP` · `PATH_INFO` · `SESSIONID` · `USERID` | No storage | No storage |
| `FILES_TMP_CONTENT` · `REMOTE_HOST` · `STATUS_LINE` · `GEO` | No storage | **Exposed to plugins**, never set by the core |
| `JSON` | No storage | Returns nil |
| `UNKNOWN` | Error placeholder only | Error placeholder only |
| `MULTIPART_` + `BOUNDARY_QUOTED` · `BOUNDARY_WHITESPACE` · `CRLF_LF_LINES` · `DATA_BEFORE` · `FILE_LIMIT_EXCEEDED` · `HEADER_FOLDING` · `INVALID_HEADER_FOLDING` · `INVALID_PART` · `LF_LINE` · `MISSING_SEMICOLON` · `UNMATCHED_BOUNDARY` | No storage | Kept for compatibility, never set |

<p class="muted">Checked against the pinned Go Coraza source</p>

Note:
Checked in Go Coraza v3.8.2-0.20261114225743-1cfa4f955a19 (the pin in e2e/go.mod):
- coraza-rs: exec compiles to nothing and rejects an argument, as Go does; expirevar and initcol compile to nothing with a load-time warning
  (coraza/src/actions/mod.rs). expirevar is stricter at load than Go (checks variable=seconds). Every variable on this slide has no arm in
  the collection lookup (coraza/src/transaction/variables.rs, `_ => None`), so it never has values.
- exec: Evaluate is an empty function. expirevar: Evaluate only logs "Expirevar was used but it's not supported". initcol: the whole Evaluate body is commented out.
- @geoLookup: returns unconditionalMatch; its own doc says "stub implementation". Rust does the same.
- AUTH_TYPE, FULL_REQUEST, IP, PATH_INFO, SESSIONID, USERID: no reference outside the variable list.
- FILES_TMP_CONTENT, REMOTE_HOST, STATUS_LINE, GEO: Go creates the collections and exposes them to plugins
  (plugintypes.TransactionVariables), but nothing in Go writes to them. A Go plugin or host could fill them; coraza-rs has no such seam for these.
- JSON: Collection() returns nil with "TODO(anuraaga): This collection seems to be missing."
- MULTIPART_* flags: Go marks each one "kept for compatibility" (internal/variables/variables.go) and nothing in Go sets them; absent from Rust storage.
  Both engines report multipart strictness through MULTIPART_STRICT_ERROR instead (Go sets it in internal/bodyprocessors/multipart.go); baseline rule 200003 denies it.
  MULTIPART_DATA_AFTER and MULTIPART_INVALID_QUOTING are also "kept for compatibility" in Go, but they are implemented in coraza-rs.
Sources: Go source above; coraza/conformance/capability-manifest.json (generated against Go d9cc9bef).

--

## An unset variable never fires

```apache
SecRule MULTIPART_UNMATCHED_BOUNDARY "@eq 1" "id:200,phase:2,deny"
SecRule REMOTE_HOST "!@endsWith .example.org" "id:201,phase:1,deny"
```

| Rule | Go Coraza | coraza-rs |
| --- | --- | --- |
| 200 | Never fires | Never fires |
| 201 (negated) | Never fires | Never fires |

**Proposal: remove the unused variables**, so a rule that uses one is refused at load

<p class="muted">CRS v4.31.0 uses none of them</p>

Note:
- Rule 200 is the rule Go's own coraza.conf-recommended comments out under "The following settings are not supported by Coraza".
- Why negation does not help: Go loops over the variable's values (internal/corazawaf/rule.go) and applies the negation per value
  in executeOperator. No values, no evaluation, no match. coraza-rs does the same: negation per value
  (coraza/src/rules/operator.rs), and no matched values means no match (coraza/src/rules/rule.rs).
- The failure is silent and one-sided: only false negatives, never an error.
- Checked: no SecRule in the embedded CRS v4.31.0 rules targets any of the 23 variables.
- Rule 201 is illustrative.

--

## Behind a Cargo feature

| Capability | Feature | coraza-rs default | With the feature | Go Coraza |
| --- | --- | --- | --- | --- |
| `@inspectFile` | `inspect-file` | Refused at load | Implemented | Implemented |
| `@rbl` | `rbl` | Refused at load | Implemented | Implemented |
| `@validateSchema` | `validate-schema` | Refused at load | Implemented | Implemented |
| `t:md5` · `t:sha1` | `fips` | On | Off: input unchanged, with an error | Same, in FIPS 140-3 mode |

<p class="muted"><code>envoy-coraza</code> builds with the defaults, so these operators fail closed</p>

Note:
- Rust: without its feature the name is rejected when the SecRule is compiled, never mapped to another operator.
  host-operators enables inspect-file and rbl. With fips, t:md5/t:sha1 return the input unchanged with an error.
- Baseline is regular Go Coraza: inspect_file.go, rbl.go and validate_schema.go (//go:build !tinygo) implement all three.
- t:md5/t:sha1: Go switches them off at run time when the binary runs in FIPS 140-3 mode (GODEBUG=fips140=on|debug|only, fips140.Enabled()),
  returning the input unchanged with the same error text ("md5 transformation is unavailable in FIPS 140-3 mode"). coraza-rs decides at build time.
- With the feature, coraza-rs implements them against those Go files, with documented differences in the capability manifest
  (e.g. @rbl queries A/AAAA only, Go also reads TXT; @validateSchema uses a different JSON Schema crate, external $ref disabled).
- Side note, not the baseline: Go's TinyGo build (coraza-proxy-wasm) registers unconditionalMatch for all three, so they are always true there.
  Possible upstream proposal: drop them from the TinyGo build so a rule using one is refused at load.
- Not on the slide: the https-audit feature (HTTPS audit-log writer, refused at load without it), since it is specific to coraza-rs.
- Where it is mapped: coraza/Cargo.toml [features]; "requires_features" in the capability manifest; coraza/README.md "Operators" and "FIPS build profile".
- envoy-coraza/Cargo.toml depends on coraza with default features only.

--

## Same rule, two engines

```apache
# Block clients on a blocklist
SecRule REMOTE_ADDR "@rbl bl.example.org" "id:100,phase:1,deny"

# Allow only clients on an allowlist
SecRule REMOTE_ADDR "!@rbl allow.example.org" "id:101,phase:1,deny"
```

| Engine | Rules 100 and 101 |
| --- | --- |
| Go Coraza | DNS lookup, as written |
| coraza-rs, default build | **Policy refused at load** |
| coraza-rs, `rbl` feature | DNS lookup, as written |

Note:
- Illustrative rules, not CRS: CRS v4.31.0 uses none of these operators.
- Go Coraza (rbl.go) resolves the address against the blocklist; so does coraza-rs with the rbl feature (A/AAAA only; Go also reads TXT).
- coraza-rs without the rbl feature rejects the operator name when the SecRule is compiled, so the policy does not load at all:
  a missing capability shows before any traffic, never as a silent miss.
- Same pattern for @inspectFile and @validateSchema.
- Side note: Go's TinyGo build makes @rbl always true, so rule 100 would deny every request and rule 101 nothing.

---

## Correctness: CRS v4.31.0 with go-ftw

<p class="big">5,312 / 5,328</p>

<p class="muted">The 16 failures are documented Apache-vs-Go differences</p>

Also checked:

- Go profile replays
- Upstream Coraza e2e suite, in Envoy
- A ledger for every deviation

Note:
- 681 rules, 336 files, 5,334 stages. The 16 are also in Go Coraza's own override list.
- Source: ftw-runner/testdata/crs/README.md.
- Replays: 50 profiles / 80 tests / 128 stages (55 / 85 / 134 multiphase). Source: coraza/tests/go_profiles_replay.rs.
- e2e: make coraza-e2e, Envoy + httpbin, pass/fail in CI.
- Ledger row: case ID, SHA-256 of the input, Go outcome, Rust outcome, reason. Source: coraza/conformance/.

---

## vs Go Coraza v3.8.1

<p class="big">0.66–0.89×</p>

<p class="muted">Rust / Go median time per transaction · faster on 6 of 6 cases</p>

Note:
- get-benign 5,199 vs 5,866 ns (0.886); get-attack 5,641 vs 7,213 (0.782); form-benign 5,411 vs 7,414 (0.730);
  form-attack 6,001 vs 9,087 (0.660); json-benign 6,693 vs 7,785 (0.860); json-attack 7,113 vs 9,397.5 (0.757).
- Parity passed on all 6 cases before timing; 3,000 samples per engine, pinned to one core.
- Small-policy 6-case workload, not CRS; laptop with frequency scaling.
- Source: docs/performance.md, coordinator baseline 2026-10-30, revision fa24e79.

--

## How we measure

1. **Identity:** hashed workload, exact revisions and Go Coraza version recorded
2. **Correctness:** both engines must agree before any timing
3. **Timing:** paired, alternating runs, pinned to one CPU
4. Run on a developer machine, **not in CI**

<p class="muted"><code>make coraza-parity</code> · <code>make coraza-bench</code> · <code>cargo bench -p libperfusion</code></p>

Note:
- make coraza-bench runs a coordinator (benchmarks/coraza/coordinator): identity gate, correctness parity gate, then timing; it writes raw samples and statistics to run.json.
  A speed ratio is published only for cases that passed parity.
- Both drivers (Rust bench driver and Go driver) run the same language-neutral JSON workload; neither may rewrite the policy or input bytes.
- libperfusion has its own benches: speed (vs libinjection C), compare (corpus), scaling (130 generated inputs).
- CI only builds and checks the Go benchmark module; it does not time anything.
- Every production runtime change benchmarks the old and new revision the same way: at least 3 paired runs, alternating which tree runs first. A gate that cannot run is reported as open, never as passed.
- Host for the published numbers: AMD Ryzen 7 PRO 7840HS laptop, CPU frequency not locked, so differences near 1 % are noise.
- Sources: benchmarks/coraza/README.md, Makefile, docs/ci.md, coraza-rs AGENTS.md "Performance gate", docs/performance.md.

--

## Memory

<p class="big">3.2× less memory</p>

<p class="muted">Peak resident memory of the benchmark process: 6,056 KB (Rust) vs 19,608 KB (Go)</p>

But Rust makes **3–15× more allocations** — open work

Note:
- Allocations per transaction under CRS v4.30.0 PL1 (Rust vs Go): benign GET 8,469 vs 2,860; GET with 50 args 81,244 vs 5,525;
  urlencoded POST 51,494 vs 5,975; JSON POST 43,990 vs 4,891.
- Still faster on every measured workload. Source: docs/performance.md.

--

## Correctness first, then speed

- Hash-order verdict flips fixed: **~2 %** cost on JSON, accepted
- Thin LTO: **8–16 %** fewer instructions per request

Note:
- HashMap → IndexMap: keyless selections followed hash order and could flip verdicts for identical requests. Within noise on 4 of 6 cases.
- Thin LTO: also 4 % less configure work; overflow checks stay on.
- Sources: docs/performance.md "Map insertion-order change"; commit 85dd60b.

---

## `envoy-coraza`

Fail closed by default

- Embeds `@recommended-conf`, enforcing
- Optional embedded **CRS v4.31.0**
- Refuses what it cannot inspect

Note:
- Bodies buffered and inspected by default (16 MiB), 64 MiB body budget.
- Refusals: 413 file uploads (no filesystem), 415 Content-Encoding other than identity, 421 unlisted authority, 503 no client address. Each has a documented opt-out.
- CRS verified by SHA-256 at build. Nightly images: ghcr.io/networking-incubator/coraza-rs and -crs.
- Source: envoy-coraza/README.md, docs/ci.md.

---

<!-- .slide: class="center" -->

## Goal: feature parity with Coraza

<p class="big">A false positive beats a false negative</p>

<p class="muted">Stricter than Go is fine — when documented</p>

Note:
- Never trade detection for speed. Fix order: detection and safety, then performance, then simplicity.
- Source: the project's private tracker process document; public counterpart: coraza/conformance/difference-ledger.md.

--

## Documented deviations

| coraza-rs | Go Coraza |
| --- | --- |
| The **first** blocking rule is the one reported | A later blocking rule overwrites it |
| XML with custom entities or a DOCTYPE declaration is **rejected** | That markup is skipped, so its content is never inspected |
| Quoted-printable multipart parts are inspected **decoded and as sent** | Only the decoded text is inspected |
| Error-log lines are **capped**: 8 matches, 1 KiB of URI | Every match and the whole URI: 245,930,171 bytes for 2,000 matches |

Note:
- First interruption: a phase 5 deny after a phase 1 deny no longer replaces it under SecRuleEngine On, matching DetectionOnly. Go's Transaction.Interrupt overwrites it in On mode.
- XML: an undeclared entity (`&p;`), a DOCTYPE with an internal subset or SYSTEM/PUBLIC identifier, and other directives are a syntax error; baseline rule 200002 answers 400. Go publishes `&p;` as written and skips directives, comments and instructions, so what a backend parser expands reached it unseen. Cost: XHTML 1.0 / SVG 1.1 documents with an external DTD are refused.
- Quoted-printable: backends disagree (Go decodes; busboy, Starlette, PHP take it as sent), so rules read both. Before, `cmd=3Bcat=20/etc/passwd` matched nothing that read the decoded text.
- Error logs: with parts H and K, Go's audit entry grew quadratically with the matches of one rule. Part K still lists every match.
- Also deviations: cookies count against SecArgumentsLimit; redirect targets have control bytes percent-encoded (no header splitting).
- Source: coraza/README.md "Behavior changes"; coraza/conformance/difference-ledger.md.

--

## The cost

- `1 or 2` is flagged as SQLi
- XHTML / SVG with a DTD are refused
- More false positives than C: **32 vs 21** of 423

Note:
- Numeric fields that carry `1 or id` / `1 or 2` need a rule exclusion (libperfusion/README.md).
- XML with an external DTD is refused unless another body processor is selected (coraza/README.md).
- libinjection false_positives.txt: C flags 21, libperfusion 32 (docs/research/libperfusion-c-binding-modsecurity.md).
- ModSecurity test 1125 stays failing by decision.

--

## How a fix lands

1. Plan, then **go / no-go**
2. Failing test first
3. Adversarial review, until approved
4. Paired performance gate

Note:
- Past fixes took 2 to 9 review rounds; reviewers found bypasses the implementers missed.
- Gates: lint, tests, parity differential, fuzzing, Envoy tests, paired perf gate (both trees, >= 3 alternating runs).
- Lands as a public PR. 178 fix commits on main so far.
- Sources: private tracker process document, coraza-rs AGENTS.md, git log.

---

## Next: dynamic modules

| Envoy 1.40, CRS | Wasm | Native |
| --- | ---: | ---: |
| Startup | 3.30 s | 1.35 s |
| Benign p50 | 18.0 ms | 14.1 ms |
| Peak resident memory | 325 MiB | 123 MiB |

<p class="muted">PR #145 · draft</p>

Note:
- envoy-coraza-dynamic: native filter via envoy.filters.http.dynamic_modules, sharing envoy-coraza-common with the Wasm filter.
- Large-body throughput 5.7 → 9.9 rps; peak resident memory with large bodies 367 → 171 MiB.
- No VM startup, no WASI surface, borrowed header and body access.
- Medians of three paired runs, from the PR description. Still a draft.

--

## Next: host settings a policy cannot undo

Today, rule text can switch inspection off:

```apache
SecRuleEngine Off
SecRule REQUEST_URI "@beginsWith /api" "id:9,phase:1,pass,ctl:ruleEngine=Off"
SecRule REQUEST_URI "@beginsWith /up" "id:10,phase:1,pass,ctl:requestBodyLimit=1073741824"
```

Proposed: the host sets it, the rules only read it

```json
"waf": { "rule_engine": "On", "rule_engine_locked": true,
         "request_body": { "access": "On", "limit": 1048576 } }
```

Note:
- Rule IDs 9 and 10 are illustrative. Both ctl actions exist today (ctl:ruleEngine, ctl:requestBodyLimit).
- Proposed contract: a locked rule engine stays On or DetectionOnly for the transaction; rules may lower a body limit, never exceed the host's ceiling.
  ctl:ruleRemoveById / ByTag stay available, so CRS tuning and exclusion plugins keep working.
- Why it is viable: CRS 4.31.0 uses no behavioral directive (706 SecRule, 55 SecRuleUpdateTargetById, 31 SecMarker, 8 SecAction, 5 SecDefaultAction, 1 SecComponentSignature).
- Of 70 directives, 34 are behavioral (engine, body access and limits, audit, upload, SecArgumentsLimit) and would move to host configuration.
- The JSON is a sketch from the research doc; none of these keys exist yet.
- Source: docs/research/host-config-vs-rule-language.md.

--

## Next: libperfusion in ModSecurity v3

A small C library, same detector as Coraza's `@detectSQLi` / `@detectXSS`

```c
/* 0 = benign, 1 = detected, -1 = internal error (treat as detected) */
int libperfusion_sqli(const char *input, size_t len, char fingerprint[8]);
int libperfusion_xss(const char *input, size_t len);
```

ModSecurity opts in at build time: `./configure --with-libperfusion`

<p class="muted">Research: viable · ~4.5–6 person-weeks · 41 / 42 ModSecurity tests agree</p>

Note:
- Test 1125 fails by decision: we keep reporting XSS on `&#330;avascript` (false positive over false negative).
- Rough probe vs libinjection-go v0.3.7: SQLi ~500 → ~235 ns/input; XSS ~270 → ~56 ns/input.
- Proposed crate libperfusion-capi (staticlib + cdylib). Every call is wrapped in catch_unwind, so a detector bug returns -1 instead of crashing an nginx or Apache worker.
- Inside ModSecurity: configure.ac finds the library with pkg-config and defines WITH_LIBPERFUSION; the Makefiles link it in place of libinjection.la;
  src/operators/libinjection_adapter.cc calls libperfusion_sqli / libperfusion_xss under #ifdef WITH_LIBPERFUSION. The default build is unchanged.
- Own symbol prefix (libperfusion_*), so both libraries can load in one process. Result values equal libinjection's injection_result_t.
- Header shortened on the slide (the doc uses LIBPERFUSION_FINGERPRINT_SIZE and adds libperfusion_version).
- Source: docs/research/libperfusion-c-binding-modsecurity.md. Proposed only, nothing built.

---

<!-- .slide: class="center" -->

## Thank you

`github.com/networking-incubator/coraza-rs`
