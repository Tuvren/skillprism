# Codebase Constitutional Audit Report: agent-readiness

- **Timestamp:** 2026-12-28-120349 (America/Santiago, UTC−03:00)
- **Target commit:** `cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f`
- **Audit depth:** deep
- **Validate summary:** 1 error, 0 warnings, 0 info. STR-008 stopped validation before the other checks.

## Executive summary

**Protect files the user did not choose to change.** Start with the removal filter and named-update selection. Then make preview, writing, ownership records and cleanup agree on individual files. A change to one guide can currently replace another guide that the preview omitted. One recorded file can authorize recursive cleanup of a mixed directory. A single-harness update can mark a second, older copy current. The commands need to make decisions about individual destinations and carry those decisions into the state record.

The strongest existing safeguards are the split between compilation and live installation, structured configuration errors, preflight rendering, schema-to-loader examples, a versioned state store and real CLI tests. The greatest leverage comes from extending those safeguards across the complete operation. Today the router, installer and updater each reconstruct part of the intended result. Project discovery can even consume an earlier build of the same source.

**Audit result.** 73 prioritized findings across A–I include 21 high-impact, 46 medium-impact and 6 low-impact cases. 69 have high confidence and 4 have medium confidence. The counts include verification, design, documentation and authority gaps. Incident frequency is unknown. A single design correction can resolve several findings. Category J separately records 14 supported premises, 12 contradictions and 1 open proof condition among 27 assumed capabilities, boundaries and contract or model sidecars. One additional stack premise is supported. All 126 assumed records are accounted for below. No certainty field was edited.

**Supplemental review.** The [HTML cross-check](#cross-check-of-the-supplied-html-audit) added nine findings and strengthened ten existing cases. All original IDs are unchanged. The new scope risk is [B-06](#b-06). A failed project lookup can send an unattended installation to user scope. The review also identified two gaps in the documentation build, [F-04](#f-04) and [D-10](#d-10). The HTML’s output-confinement concern remains unverified and outside the confirmed count.

| Decision for a maintainer | Highest-value evidence | What would demonstrate success |
|---|---|---|
| Make scope and consent explicit | B-01, A-01, B-02 through B-06 | Empty filters cannot expand a deletion. A refusal grants no new ownership. Cleanup preserves unowned neighbors. |
| Use one checked set of outputs | A-03, A-04, A-14 through A-17, A-28, E-03 | A preview names every planned change. Files, metadata and installed hashes agree with actual decisions. |
| Represent partial progress honestly | A-05 through A-08, A-12, D-01 | A retry reaches the remaining target at the same upstream revision. Ownership survives skips and errors. |
| Compile from the intended source | A-09 through A-11, A-18, A-22, A-23 | Prior builds do not change discovery. Inherited values and missing-reference diagnostics follow the authored source. |
| Reconcile before scheduling | G-04, I-01, J-05, J-10, J-11, J-13, J-26 | Preserve the accepted compile-only model and recovered deferrals. Establish the exact release and command-tree evidence still required. |

### A worked example of an incorrect success

This trace follows A-05 through the source. Use one uniquely named skill below a `file://` Git root tracking a branch, as in `tests/distribution.rs:525-549`. A bare local path skips updating at `src/distribution/update.rs:272-276`. The trace assumes two independent destinations, a recorded commit and an unchanged upstream between the calls. A and B denote commits with different output for both harnesses. This is a predicted sequence, with the exact branches shown for verification.

| Step | Claude bytes | OpenCode bytes | Record-wide revision | Decision |
|---|---|---|---|---|
| Both installed at A | A | A | A | The record holds hashes for both destinations. |
| Upstream advances to B | A | A | A | The remote comparison sees a change. |
| Apply `update NAME -H claude --force` | B | A | B | The filtered loop retains the old OpenCode hash but saves B on the record, `src/distribution/update.rs:235-238,386-395,439-444,476-487,520-538`. |
| Apply `update NAME -H opencode --force` | B | A | B | The equality check returns before the pending target is examined, `src/distribution/update.rs:288-293,353-355`. |
| Required result after both approvals | B | B | B if all targets are verified, otherwise unknown | Keep the shortcut disabled until the record’s completeness is established. |

A conservative implementation may clear `resolvedRef` on partial updates and establish a new shared revision during the next full check. A focused regression should compare the two file contents and the two stored hashes. Checking only the shared revision would miss the stale file.

**Consent depends on the command.** `add -y` skips prompting and refuses an existing primary. `update -y` permits replacement. `remove --all` skips confirmation within the selection. These are intentional differences in `src/cli.rs:302-313,343-350,363-369` and `src/distribution/remove.rs:85-93`. Keep the distinctions. B-04 covers the separate asset-copy exception.

**How to read this report.** Use the [ranked findings](#findings-table) for individual cases, the [guide assessment](#agent-readiness-and-the-seven-layers) for the shared design, the [record ledger](#category-j-findings-and-record-dispositions) for assumptions, and the [authority review](#authority-and-existing-obligations) for existing ownership. The [planning handoff](#handoff-to-planning) preserves the stopping point. A proposed check is a way to confirm or falsify the claim in future engineering work. No proposed check is presented as a local run.

## Scope and evidence

- **Baseline** — The working tree began clean on `master` at tag `v0.6.0`. Repository line references use that revision. External checks are dated 2026-12-28. The target tree contained 255 tracked paths, including 88 constitution files, 48 source files, 32 test and fixture paths, 46 site files, 15 examples, the npm package, build environment and workflows. The walk included 254 text files and one PNG inspected as an asset. Generated and ignored directories were outside the source baseline.
- **Method** — Eight parallel read-only investigations covered lifecycle, routing, templates, configuration, distribution sources, delivery, author experience and authority. The lead followed claims through callers, contracts, tests, change history and counterexamples. The same eight agents rotated responsibilities for a second review of all 64 original findings and 28 record assessments. For the supplemental HTML, eight focused passes checked the measurements, underlying code, existing owners and upstream behavior. Four cross-reviews examined the nine new and ten amended findings. The lead checked the evidence and incorporated corrections to triggers, ownership and scope. The report is the only authored artifact.
- **Validation limit** — Bun 1.4.5 ran `bun run ~/.codex/skills/constitution-tooling/scripts/cli.ts validate --root "$PWD" --json`. Tooling 0.5.0 returned exit 1 and only STR-008. The legacy `.constitution/prd/` directory and `schema_version: 1` precede `product/` and schema 2. The command returns before normal checks. Zero warnings and info here describe the early return. No complete schema, drift or obligation pass is implied. No migration was run.
- **Evidence standard** — High confidence means the relevant branch, stored artifact or mismatch is directly inspectable. Conditional scenarios establish reachable behavior under their stated inputs. Medium confidence identifies an environmental premise to test. No latency, incident frequency or local execution result was estimated. Security coverage addresses ordinary user consent, file ownership, defensive controls and documented client behavior. It excludes offensive testing and vulnerability discovery. No credentials or user install data were needed.
- **Read-only boundary** — No project binary, test suite, formatter, hook, installer, package publication, site build, browser script or remote workflow was run by this audit. Existing run records, release archives and public pages were inspected without executing their contents. The audit-improvements skill precludes the normal mutating verification loop for this report. The owner gates remain required for code changes.

### Repository and delivery evidence

| Surface | What was verified | Evidence limit |
|---|---|---|
| History | `git log --oneline -30` covers `405b7fe` through `cd293c0` out of 70 commits. The last 30 touched `CHANGELOG.md` 12 times, `Cargo.toml` 9, `Cargo.lock` and `tests/integration.rs` 8 each, `src/cli.rs` 6 and `src/engine/mod.rs` 5. Added plus removed lines were highest in `remove.rs` (1,257 in one change), loader project code (609) and install (553) among Rust source files. | The 43 Rust files under `src` have a 286-line median, including colocated tests. These measurements guided investigation. Size and churn alone justify no refactor. |
| Contribution model | `npm/README.md:63-71` accepts pull requests. `.github/workflows/ci.yml:3-36` runs on pull requests and pushes to master. [Both jobs for this SHA](https://github.com/Tuvren/skillprism/actions/runs/44664564206) succeeded on Ubuntu and macOS 15, including Build, Test, Clippy and Format. | This is historical execution of the checked-in tests. The source contains 350 unit and 118 integration `#[test]` markers. These counts do not measure executions or coverage. |
| Release | [The release run](https://github.com/Tuvren/skillprism/actions/runs/44664564253) and [npm metadata](https://registry.npmjs.org/skillprism/0.6.0) match the target. All three [v0.6.0 archives](https://github.com/Tuvren/skillprism/releases/tag/v0.6.0) contain the executable, README, license, notice and man page. Streamed archive hashes matched both [release checksums](https://github.com/Tuvren/skillprism/releases/download/v0.6.0/checksums.json) and the [published npm package](https://registry.npmjs.org/skillprism/-/skillprism-0.6.0.tgz). | Packaging and publication do not establish native startup on every host. The local man page is ignored by `.gitignore:7`. The archived copy is generated separately. |
| Site | [The site run](https://github.com/Tuvren/skillprism/actions/runs/44664564241) succeeded. All 20 rendered content pages were reachable. The 596 internal page and fragment link occurrences inspected resolved within that set. Four section indexes explicitly specify `render: never`. The deployed [project](https://tuvren.github.io/skillprism/schema/v1/skillprism.json), [skill](https://tuvren.github.io/skillprism/schema/v1/skill.json) and [harness](https://tuvren.github.io/skillprism/schema/v1/harness.json) JSON files matched repository bytes. | HTML and resource inspection verified linkage. Interactive layout behavior remains untested. No general assertion about third-party links is made. |
| Stored evidence | The six log sizes and SHA-256 values match the manifests for SKP-K001, K002, L002, L003, L004 and M003. K001 has 1,335 bytes, the others 985 each. The six short run commits resolve locally but are outside the target’s ancestry. The logs entered master in `f10906a`, `33b09d4` and `7d43400`. | Each manifest names a validate-examples regression check. The logs were recorded after the cited run commits. They cannot prove new rendering, installation, diagnostics, publication or present-day behavior. |

### Build and verification contracts

Rust 2024 uses one binary crate with the 1.85 minimum and toolchain selection in `Cargo.toml:1-5` and `rust-toolchain.toml:1-4`. Clap dispatches into synchronous modules, YAML and Serde load configuration, MiniJinja renders content, and typed errors feed miette. There is no separately declared typecheck. Compilation and Clippy cover Rust type checking. The ESM npm entrypoint, Hugo templates and local browser helpers have separate execution paths.

| Owner or path | Actual commands | Interpretation |
|---|---|---|
| Repository owner | `cargo build`, `cargo test`, `cargo clippy -- -D warnings`, `cargo fmt --check` | `AGENTS.md:9-31` and `.constitution/tech-spec/guidelines.md:1-24` agree on the core checks. `src/main.rs:15` denies Clippy all, pedantic and nursery groups. |
| Contribution CI | `cargo build --locked --all-targets`, `cargo test --locked`, `cargo clippy --all-targets -- -D warnings`, `cargo fmt --check` | `.github/workflows/ci.yml:20-36` and `scripts/ci-check.sh:37-40` use the wider target set. Keep this path separate from publishing and deployment. |
| Release and docs | `cargo build --release --locked`, with `--target` in release builds, `cargo doc --no-deps --document-private-items`, `cargo publish --dry-run`, `hugo --gc --minify -s site` | These are distinct checks with different purposes. The Pages workflow runs Hugo under `site/` and supplies a base URL. Neither a dry run nor authentication establishes delivery. |
| Local development | `devenv shell`, `devenv test`, `pre-commit run --all-files`, `hugo server -s site` | `devenv.nix:22-43` enables Rust and the formatting and Clippy hooks. Hook success alone does not exercise the CLI. The two declared live recipes remain example validation and empty listing. |

The lock contains 180 package records including the project. All 17 unique direct crate versions were present and unyanked in the [Cargo sparse index](https://doc.rust-lang.org/cargo/reference/registry-index.html#index-files) at inspection. Multiple locked versions of `getrandom`, `r-efi`, `syn` and `unicode-width` are transitive. This check covers registry inventory and publication status only.

| Role | Resolved versions |
|---|---|
| Commands and I/O | `clap 4.6.1`, `clap_complete 4.6.5`, `clap_mangen 0.3.0`, `ctrlc 3.5.2`, `dialoguer 0.12.0` |
| Rendering and data | `minijinja 2.21.0`, `serde 1.0.228`, `serde_json 1.0.150`, `yaml_serde 0.10.4` |
| Diagnostics and comparison | `miette 7.6.0`, `thiserror 2.0.18`, `similar 2.7.0`, `sha2 0.10.9` |
| Additional development dependencies | `assert_cmd 2.2.2`, `jsonschema 0.49.4`, `predicates 3.1.4`, `tempfile 3.27.0` |

Do not roll major upgrades into the behavioral fixes. [MiniJinja 3](https://github.com/mitsuhiko/minijinja/blob/main/CHANGELOG.md#300) removes the serialization entry used at `src/engine/context.rs:52,93-116,168` and changes JSON formatting. [sha2 0.11.3 metadata](https://index.crates.io/sh/a2/sha2) requires Rust 1.88. Recheck output snapshots and minimum compiler support in any separately authorized migration.

The [CI annotations](https://github.com/Tuvren/skillprism/actions/runs/44664564206) also record automatic Node 24 execution of checkout v4 after the [2026 runner transition](https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/). Pages already uses checkout v7. Align tested action versions independently of the npm user runtime.

The [toolchain action](https://github.com/dtolnay/rust-toolchain/blob/stable/action.yml#L112-L118) attempts to set a default and tolerates failure. The [repository’s rustup override](https://github.com/rust-lang/rustup/blob/main/doc/user-guide/src/overrides.md) can still select 1.85. All three v0.6.0 executables contain source paths from [Rust 1.85.1](https://github.com/rust-lang/rust/releases/tag/1.85.1), revision `4eb161250`. The Linux binary also contains an embedded rustc 1.85.1 compiler string. This is static corroboration, with no execution or toolchain log implied. D-06 requests direct compiler evidence for future releases.

## Agent readiness and the seven layers

This assessment applies the [provided structural trust guide, revision f0bedab](https://gist.github.com/SkrOYC/aa9710e61029e633f1ab9376cd871e82/f0bedabdf5a4ed14a80afc7ef3b9d64697f64017). It gives the most weight to code shape and repeatable checks. An instruction to remember all variants of a write is especially weak here. Prove one behavior locally, remove conflicting examples, then scale the check to contributions.

### Checklist applied to this repository

| Guide question | Current evidence | Smallest useful intervention |
|---|---|---|
| Boundaries | The compiler and installer share typed pairs. Output decisions diverge after rendering, as A-03 and A-14 show. | Make an already checked output set the input to preview and apply. Keep the single-crate decision. |
| Public surfaces | Distribution hides its eight children at `src/distribution/mod.rs:23-38`. The router exposes path and diff modules plus broad re-exports at `src/router/mod.rs:15-32`. | Keep raw writers and collision details private once E-03 supplies the needed entrypoints. Avoid a new public library. |
| Teaching errors | Config diagnostics preserve parser context at `src/loader/yaml.rs:21-63`. Distribution and collision handling discard some of it. | Extend the same error representation across commands and test the suggested recovery, G-05/G-06. |
| Hazardous primitives | Regular copies, recursive cleanup and unchecked state construction occur outside the primary decision path. Test helpers change global environment. | Confine production destination writes to the router, scaffold creation to the scaffolder, and state replacement to the store. Exempt source staging explicitly. Prefer visibility and types first, with a narrow check for raw calls that Rust visibility cannot constrain. |
| Pattern hygiene | The real quickstart config is current but its rendered instructions teach the retired key. One failing unit fixture embeds a removed project field. | Correct H-01, retire the false-positive fixture in D-03, retain intentionally invalid migration fixtures with expected outcomes. |
| Reproducible feedback | Locked contribution CI and a pinned toolchain already exist. First setup, subprocess fixtures and the launcher are weaker. | Fix G-01, D-04 and D-05. Give agents a single documented path to the same four checks as CI. |
| Runtime proof | The built CLI, example project, temporary-home drivers and six historical logs provide a starting point. | Extend the public driver with the feature map below. Capture bytes and state, then review the small resulting diff. |
| Regression prevention | YAML, schema and CLI regressions have good focused cases. Cross-command transitions and current-then-skipped outputs remain weak. | Add deterministic transition cases and explicit negative controls before generalizing. Exercise both different and shared physical destinations. |
| Evaluated guidance | The guide file omits live state and npm automation. The repository contains no identified blinded comparison establishing which prose helps. | Correct those facts now. Later compare two guidance versions on identical clean revisions with the same tasks and tools. Blind the scorer to the version. Keep necessary owner rules regardless of the result. |

### A small design that makes the checks possible

1. **Codebase shape.** Resolve a project or standalone source into stable skill identities and one ordered inventory. Resolve harness selections once, preserving omission, valid nonempty selection and explicit rejection. Carry the canonical harness id separately from display labels. Use a typed install key that requires a project root for new project records. Preserve a compatibility path for legacy records. Maintain a distinct operation for a user-scoped record’s configuration provenance.
2. **Static analysis.** Make the render boundary accept only validated pairs, and the write boundary accept only a collision-checked inventory. Expose a read-only store view for previews. Use exhaustive matches for omitted outputs, approved changes, identical shared output, refusals and failures. Give a boundary-check failure the name of the permitted API. Keep the exception for independent capability flags expressly allowed by `.constitution/tasks/completed/EPIC-G-code-quality.yaml:103-110`. The rationale at `src/registry/types.rs:15-17` counts eight booleans, while lines 52–76 define six booleans and two limits. A count-free rationale would age better. There is no need to turn independent capabilities into a state machine.
3. **Testing.** Derive expected destination sets independently of production path planning. Compare the exact leaves, owner sets, hashes, summaries and exit codes. Start with two skills, two harnesses and two source revisions. The fixture should include different and identical target directories, one local edit and one conditional omission. Preserve the file and scaffold checks in `tests/schemas.rs:178-291` and the real-loader comparisons at `src/types/project.rs:209-228,251-274,317-356`, `src/loader/project.rs:555-578` and `src/registry/types.rs:148-170`.
4. **Formal reasoning.** A small finite-state model of ownership is sufficient to start. For each physical path track the owner set, last applied baseline, current bytes and desired bytes or omission at the selected revision. Model absence, unmanaged presence and shared owners. Track whether the record-wide revision is safe to reuse. Exercise add, decline, refresh, removal and a failure after the first accepted write. A checker that can reproduce a minimal failing sequence is useful. The evidence does not justify adopting a new proof toolchain or modeling the whole CLI.
5. **Runtime.** Before mutation, diagnose inconsistent ownership and overlapping file and directory paths. After each completed skill, derive the persisted file list from actual outcomes. Keep a truthful recoverable record after an I/O error. Keep ordinary output stable, and use the existing verbose stream for counts, source locations and decision reasons. Retain the no-telemetry policy at `.constitution/architecture/resilience.md:28-34`.
6. **Feedback loop.** Establish these cases locally with isolated projects, home and config roots. Reuse them in pull-request CI where the existing contribution model applies. Keep the credential-free launcher fixture independent of release, signing and deployment. Prefer counters and deterministic synchronization to flaky timing limits.
7. **Agent judgment.** Reserve the owner interview for choices such as retained stale files, custom harness provenance, manifest consumer promises and runtime support. A useful future guidance evaluation compares correct writer selection, avoiding a destructive retry, identifying npm publication consequences and producing decisive evidence. Score correctness, regressions, unnecessary edits and time to verified result. No such evaluation was run here.

**Depth and deletion tests.** Removing the registry would distribute precedence, aliases and embedded definitions into several commands. Removing the state layer would spread version checks, identity, permissions and replacement. Those boundaries earn their place. By contrast, deleting the three free forwarding functions in `src/loader/project.rs:335-361` would mostly change call spelling. The existing export comment at `src/loader/mod.rs:20-24` records why helpers are exposed. Reducing repeated discovery behind that interface is more valuable than deleting wrappers. The strongest missing boundary is a single decision about what an operation will own and change.

**Where the boundary should sit.** Make selection and destination policy explicit before performing I/O on final paths. The following is a design sketch for E-03. The existing engine stays responsible for rendering and the state store stays responsible for durable records.

```mermaid
flowchart TD
    S["Stable source identities and selected harnesses"] --> T["Typed source, resolve and validate"]
    S --> L["Plain source and its assets"]
    T --> R{"Primary render"}
    R -->|Empty| O["Omit pair and preserve prior ownership information"]
    R -->|Present| E["Generated files and static assets for this pair"]
    L --> P["Check destinations, shared owners and prospective aggregates"]
    E --> P
    O --> P
    P --> V["Preview without mutation"]
    P --> C["Collect consent for planned changes"]
    C --> F["Recheck dependent files and final aggregates"]
    F --> W["Apply approved operations and retain outcomes"]
    W -->|Build| B["Build summary"]
    W -->|Distribution| D["Checkpoint completed work and retain pending changes"]
```

This diagram covers successful preflight and ordinary omissions. Invalid input and conflicts stop the affected operation before application. Plain sources contribute copied files directly. A skipped primary cannot contribute fresh assets or manifest metadata. Check the final aggregate after refusals and account for failed writes before publishing dependent output. Build reads existing destinations without opening install state. Distribution also compares prior records when present. A shared target needs one physical write and enough owner information to survive removal of one harness.

### Behavior to preserve across refactors

| Invariant | Smallest sequence that distinguishes correct behavior | Evidence to inspect |
|---|---|---|
| Selection never expands accidentally | Install equal names at two roots and user scope, select one by name, repeat with an explicitly blank removal filter | Selected identities, unchanged other roots, usage result, before and after state |
| Preview is observational | Start without a store, preview update, seed one store and a populated tree, preview changed and unchanged assets | Absence or identical mode and bytes, precise changed path set, no writes |
| Refusal creates no new ownership | Place a local file, decline replacement, then inspect list and attempt scoped removal | Unchanged original bytes and prior provenance after refusal. Exclude foreign files from subsequent removal. Persist approved changes to independent destinations. |
| Shared output survives while needed | Add equal bytes for two harnesses, remove one, remove the last. Repeat with unequal bytes. | One physical copy while owned, personal neighbors intact, no divergent write for that skill |
| Mixed directories stay consistent | Edit guide A locally, change B upstream and retain a sidecar in the same directory | Only B changes. The local edit and the current sidecar survive. |
| Interrupted work is attributable | Fail after the first successful write, or on the second skill’s removal | Record completed writes accurately, preserve earlier successful skills and make remaining work retryable |
| Progress is retryable | Install A, move to B, update one harness, decline another, retry at B | Only completed destinations are current. A retry reaches the remaining target at the same revision. |
| Omission is a first-class result | Emit a sidecar and extra template, turn each off and on, then disable the main render | Accurate preview, clear retention or retirement, no newly claimed absent files |
| Source and output stay separate | Build a project with a custom root, groups and differing harness bodies, then list and install it | Same source identity set before and after build, matching inherited values and correct format |

### Feature map for public verification

| User goal | Current executable evidence in the repository | Most decisive extension |
|---|---|---|
| Bootstrap and configure | `tests/integration.rs:609-776`, `tests/schemas.rs:237-279` | Retried scaffolds and numeric names. Reuse the init recipe route. |
| Diagnose an authoring mistake | `tests/integration.rs:304-607`, `tests/rendered_templates.rs:141-194` | Detect a bad extra template and independent metadata in one pass. Check stderr with the original path. |
| Discover commands | `tests/integration.rs:927-945,1077-1089`, `tests/skills_cli_compliance.rs:219-255` | Verify the exact clap tree, shell coverage and rejected build scope. |
| Compile and inspect output | `tests/integration.rs:777-850,948-995`, `tests/examples.rs:101-266`, `tests/manifest_json.rs:139-219`, `tests/rendered_frontmatter.rs:526-590` | Verify complete inventories before and after preview, a rejected write and a second build. Preserve sentinel files in both live roots. |
| Install, update and remove | `tests/distribution.rs:250-348,444-687,856-991`, `tests/skills_cli_compliance.rs:259-471` | Extend the local Git fixture from clean success to filtered, declined, empty and failed transitions. |
| Use the package or website | `npm/bin/cli.mjs:221-248`, `site/scripts/desktop-stress.ts:12-44`, `site/scripts/visual-capture.ts:18-31` | Offline command results, native version evidence and keyboard or breakpoint behavior. Screenshots alone cannot prove the interaction. |

A compact proof artifact should identify the revision, command and environment class, then show exit status, stdout and stderr separately, expected and observed path changes and the relevant state delta. Keep fixture values synthetic. A before-and-after comparison should include the paths expected to stay untouched.

## Cross-check of the supplied HTML audit

The owner supplied `skillprism_agent_readiness_audit.html` on 2026-12-28. Its stated version and commit match this audit (`v0.6.0`, `cd293c0`, HTML lines 467–469 and 1042–1046). The file is 54,112 bytes, SHA-256 `0438b737fcdaeefc2af1d209dc726dc4bc37220e0234af0d3c5c3bcd10aaca4f`. Bare line numbers in this section refer to that input. Repository references use `path:line`. The source and its contracts determined which claims warranted changes. Neither report ran the local application suite. The source-based confidence labels still apply.

### What changed in the audit

| Input | Added findings | What the source review established |
|---|---|---|
| Environment and selection, lines 756–758 and 990–995 | [B-06](#b-06), [A-31](#a-31) | Failed discovery can be mistaken for no project. Literal home expansion has different empty-value semantics from the store and router. Centralize the rule for nonempty home paths and distinguish project lookup failures from absence. |
| File staging, lines 784–789 | [A-28](#a-28) | A normal returned failure can leave a sibling behind in either output or state. That differs from accepted interruption residue. |
| Process and contract checks, lines 806–810 and 849–859 | [A-29](#a-29), [A-30](#a-30) | The source table has coverage. Combining a source selector with `--all` can nevertheless re-enable a skill filter. A timeout can stop governing the operation while its output drains. The latter remains conditional. |
| Module ownership and exceptions, lines 751–758, 928–931 and 990–995 | [E-04](#e-04), [G-08](#g-08) | An unused re-export creates a reverse source dependency. Some lint exceptions have lost their purpose. |
| Site delivery, lines 914 and 964–967 | [F-04](#f-04), [D-10](#d-10) | The Hugo download lacks the local digest check. The same version has already been rebuilt. The rendered site lacks a pull-request check. |

A-28, E-04, G-08, F-04 and D-10 carry forward observations from the HTML. B-06, A-29, A-30 and A-31 arose while tracing the affected entrypoints. The previously recorded 64 findings and 28 assumption assessments keep their identifiers. The ten expanded entries are [D-03](#d-03), [D-04](#d-04), [D-05](#d-05), [D-06](#d-06), [D-07](#d-07), [D-09](#d-09), [E-03](#e-03), [F-01](#f-01), [G-02](#g-02) and [H-06](#h-06). This cross-check creates no additional product requirements or owner rulings.

### Evidence that changes the interpretation

| Supplemental topic and HTML lines | Verified disposition |
|---|---|
| Visibility and isolation, lines 472–473 and 751–753 | The 201 unrestricted and four crate-qualified declarations exclude fields and tests. There are 132 unrestricted fields and 12 `pub(super)` declarations separately. [Rust visibility](https://doc.rust-lang.org/reference/visibility-and-privacy.html) depends on ancestor modules and re-exports. The root modules are private in `src/main.rs:17-27`. Blanket conversion can also conflict with [Clippy 1.85’s visibility lint](https://clippy.rust-lang.org/rust-1.85.0/index.html#redundant_pub_crate), as noted at `src/loader/project.rs:330-334`. E-04 targets a specific redundant path. |
| Matching imports to the architecture table, lines 753 and 994 | `.constitution/architecture/boundaries.yaml:47-78,143-166` describes participants and logical flow. The compiler also calls discovery directly at `src/validator/mod.rs:296`, `src/engine/mod.rs:209` and `src/router/mod.rs:240`. A search limited to import statements would miss all three. `ResolvedPair`, `HarnessOutput` and `HarnessDefinition` live in their producing modules at `src/resolver/mod.rs:23`, `src/engine/mod.rs:35` and `src/registry/types.rs:26`. Update the Stage 3 type inventory before checking allowed dependencies. The state-to-router reference at `src/state/installed.rs:515-516,729-751` is test-only. |
| CLI coverage, source parsing and Serde comparisons, lines 819–887 | Of 118 integration test functions, 110 contain a direct or helper-mediated CLI invocation. Eight inspect files or data without launching it, at `tests/integration.rs:107-158`, `tests/schemas.rs:99-221,282-291` and `tests/skills_cli_compliance.rs:160-216`. `src/distribution/source.rs:899-965` iterates all 12 pinned input cases. `tests/skills_cli_compliance.rs:259-471` checks actual destinations and listing. `src/types/project.rs:209-231,251-356,364-372`, `src/loader/project.rs:555-595` and `src/registry/types.rs:148-205` compare fields, required keys and samples. These are real controls with the documented OD-02 limitations. |
| Offline Git behavior and prompt verification, lines 806–810 and 849–852 | `tests/distribution.rs:444-498,525-687` uses real Git with local repositories. `src/distribution/network.rs:683-744` tests two successful metadata queries. Keep both and add controlled process outcomes for fallback and cleanup, F-01, E-02 and A-30. D-09 needs an actual terminal even if response parsing is extracted. The valid preview command is `build --diff`. `validate` has no such flag at `src/cli.rs:48-71`. |
| Coverage of recent fixes, lines 819 and 869–873 | Empty rendering has build checks at `tests/rendered_templates.rs:197-284`. The distribution exercise at `tests/distribution.rs:616-687` uses nonempty extras. A-07 remains necessary. The documentation scanner can miss an unfiltered interpolation on a partially filtered line, D-03. |
| An output-confinement concern, lines 770–783 | **Externally reported, unverified.** Retain NFC-06 and SKP-D001 as the governing controls. Require evidence that final destinations stay within the intended output root for both creation and replacement before claiming full coverage. This review did not reproduce the reported issue or count it as a confirmed defect. |
| Atomicity and durability, lines 784–789 and 1003 | ADR-0005 commits to sibling replacement and allows staging residue on interruption. State already syncs file data at `src/state/installed.rs:390-410`. The router uses write and rename. [File synchronization](https://doc.rust-lang.org/std/fs/struct.File.html#method.sync_all) alone cannot establish [directory-entry durability on Linux](https://man7.org/linux/man-pages/man2/fsync.2.html). Define a power-loss requirement before trading throughput for that stronger contract. |
| Checksum handling and publishing history, lines 793–802 and 958–961 | `npm/bin/cli.mjs:63-124` looks up embedded and published values, warns on absence, and throws on mismatch. The published 0.6.0 package contains the correct current values. Missing evidence still permits execution under the explicit `79a1c59` policy. Keep that residual risk visible and test each outcome in D-05. The unused `unlink` import at line 18 can be removed during related work. |
| Release compiler selection and archive checks, lines 952–955 | The inspected artifacts support Rust 1.85.1. D-06 now covers masked archive-member copy failures. Record the actual compiler and native host results. Keep contribution verification separate from publishing. The npm tarball contains four files, and the relative license links at `npm/README.md:5,75` lack a package-local target. A stable repository link would clarify that documentation. |
| Tooling recommendations and owner decisions, lines 895–1010 | All 15 capabilities are marked assumed. Repository evidence supports eight and contradicts seven. Five identical smoke logs record the same example validation result. Preserve the three live-recipe routes and owner control over OD-01/02. Locking remains deferred under the single-writer model at `.constitution/spikes/SPK-SKP-I001.md:144`. The site helpers explicitly describe local QA. Their lack of a separate package or TypeScript config alone creates no product requirement. |

### Measurements and recommended checks

The independent recount uses physical lines including blanks and comments. A `#[cfg(test)]` attribute and the item, block or statement it gates count as test text. This includes the small conditional blocks in `src/cli.rs:881-884`, `src/router/overwrite.rs:36-40`, `src/distribution/update.rs:555-558,1199-1200` and `src/state/installed.rs:205-208,301-304,307-310,318-321`. The 43 Rust files and five embedded YAML definitions make up the 48 paths under `src/`. The 19,867 Rust lines split into 12,147 non-test and 7,720 test-only lines. Including YAML, `src/` contains 19,987 physical lines. Distribution accounts for 5,197 non-test lines, or 42.8%. The 88 tracked constitution paths total 366,312 bytes in Git before this report. Neither size measurement establishes complexity or drift.

| Recount | What it supports |
|---|---|
| 30 outer and one inner allowance, covering 38 references to nine distinct lints. Fourteen carry an adjacent or same-line `// reason:` marker. Seventeen lack it. Ten have neither a preceding comment block nor a same-line comment. Distribution has 15 of 31. | Remove demonstrably stale suppressions under G-08. An explanation in prose differs from the compiler’s `reason` metadata. Keep the scope-specific SKP-G005 exception. |
| Among scaffold and distribution, 26 direct filesystem operations comprise nine directory creations, ten writes, two copies and five removals. | The count includes legitimate setup and cleanup and excludes the regular copy at `src/router/write.rs:101`. Focus on actual destination mutations, B-03/B-04 and A-03. |
| Nine non-test `.unwrap()` calls, eight in distribution and six in update. Eighteen allowances mention `too_many_arguments`. One production `#[must_use]` appears at `src/registry/mod.rs:194`. | Some prerequisites are already checked, as at `src/distribution/update.rs:52-58,278-286,353-357`. Prioritize typed selections, keys and write results that prevent demonstrated mistakes. Avoid a wrapper or panic claim based solely on a count. |
| Seven `Instant` reads and six `SystemTime` reads. Eleven `var`, one `var_os` and three `temp_dir` calls. Five production subprocess constructors all live in `src/distribution/network.rs:359,392,423,571,614`. | Separate elapsed time, persisted timestamps and staging identities. A-31 motivates consistent home resolution. Keep the existing subprocess boundary and test the behavior behind it. |
| Five `process::exit` calls in CLI and main, plus a Unix signal exit. Of 45 print macros outside those two files, 42 occur in distribution. | Preserve required data streams and prompt behavior. `.constitution/tech-spec/guidelines.md:340-347` needs the exceptions in H-06. A global print ban would also flag intended output. |

**Adopt checks in a safe order.** The HTML snippets at lines 1017–1035 require adaptation. The [pinned reason lint](https://github.com/rust-lang/rust/blob/1.85.0/src/tools/clippy/clippy_lints/src/attrs/allow_attributes_without_reason.rs#L10-L32) checks attribute metadata. None of the 31 exceptions currently has it. An [unfulfilled expectation](https://doc.rust-lang.org/reference/attributes/diagnostics.html#the-expect-attribute) can itself fail the warning gate, and [test exemptions in this compiler](https://github.com/rust-lang/rust/blob/1.85.0/src/tools/clippy/clippy_config/src/conf.rs#L291-L330) require explicit configuration. Check both production and test builds before moving crate-level policy into a package-wide lint table.

A raw write ban would also match the current writer at `src/router/write.rs:41`. The suggested `router::write` module is private, so sibling modules cannot use that path. The existing re-export at `src/router/mod.rs:15-32` permits byte replacement but supplies no consent decision. Establish E-03’s checked operation first, then make a forbidden direct destination change point to it. Use one allowed example and one rejected example for each guard.

**Protect properties that already matter.** Extend `src/engine/mod.rs:338-380` with generated Unicode, quotes, controls, line breaks and empty strings at the scalar boundary. For the CLI manifest checks at `tests/manifest_json.rs:83-137`, generate nonempty descriptions inside the selected harness limits. Empty and over-limit descriptions are rejection cases at `src/validator/spec.rs:132-155`. Compare accepted parsed output with the original values. Keep reproducible failing inputs. For state, exercise the transition table above with varied operation order. Compare stderr and stdout with the intended public contract using synthetic fixture values. These checks have a concrete failure condition even without introducing a new test framework.

## Findings table

Ordered by practical leverage, including impact, effort, confidence and the risk of changing current behavior. Select an ID for the full finding or the evidence link for the primary source at the audited commit. Complete file paths and line ranges appear in the detail. High impact denotes a credible risk to user files, correctness of installed copies or a materially wrong success result. Risk describes the proposed change. S, M and L indicate approximately one, two to three and five or more points. The linked fixes and design findings overlap and should not be summed.

| # | Finding | Category | Impact | Effort | Risk | Confidence | Evidence |
|---|---------|----------|--------|--------|------|------------|----------|
| [B-01](#b-01) | An empty removal filter expands to every harness | File safety | High | S | LOW | HIGH | [`remove.rs:179`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/distribution/remove.rs#L179-L196) |
| [A-01](#a-01) | A named update can miss the requested installation | Correctness | High | S | LOW | HIGH | [`update.rs:171`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/distribution/update.rs#L171-L191) |
| [B-02](#b-02) | Removing one tracked file can erase its untracked siblings | File safety | High | M | MED | HIGH | [`remove.rs:306`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/distribution/remove.rs#L306-L325) |
| [B-03](#b-03) | Scaffolding can replace edited source files | File safety | High | M | LOW | HIGH | [`skill.rs:60`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/scaffold/skill.rs#L60-L76) |
| [B-04](#b-04) | Ordinary assets bypass overwrite consent and atomic replacement | File safety | High | M | MED | HIGH | [`write.rs:81`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/router/write.rs#L81-L103) |
| [A-03](#a-03) | An asset update can overwrite files absent from the preview | Correctness | High | M | MED | HIGH | [`update.rs:1023`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/distribution/update.rs#L1023-L1059) |
| [A-04](#a-04) | Asset pruning can delete a sidecar still required by the harness | Correctness | High | M | MED | HIGH | [`update.rs:943`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/distribution/update.rs#L943-L961) |
| [A-05](#a-05) | A partial update can mark an older copy current | Correctness | High | M | MED | HIGH | [`update.rs:288`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/distribution/update.rs#L288-L293) |
| [A-09](#a-09) | Installing a project can install its old build first | Correctness | High | M | MED | HIGH | [`install.rs:628`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/distribution/install.rs#L628-L678) |
| [A-13](#a-13) | Unattended add can include unselected custom definitions | Correctness | High | S | LOW | HIGH | [`add.rs:200`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/distribution/add.rs#L200-L220) |
| [B-06](#b-06) | Failed project discovery can change the default live install scope | File safety | High | S | MED | HIGH | [`add.rs:89`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/distribution/add.rs#L89-L107) |
| [H-03](#h-03) | The migration guide can prompt unnecessary manual deletion | Documentation | High | S | LOW | HIGH | [`move-pre-0-4-installs.md:32`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/site/content/docs/how-to/move-pre-0-4-installs.md#L32-L34) |
| [A-24](#a-24) | A matching ref suffix can suppress a real update | Correctness | High | S | LOW | HIGH | [`network.rs:193`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/distribution/network.rs#L193-L214) |
| [B-05](#b-05) | Declining a file overwrite during add can transfer ownership | File safety | High | M | MED | HIGH | [`install.rs:915`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/distribution/install.rs#L915-L926) |
| [A-06](#a-06) | Re-adding one harness forgets the others | Correctness | High | M | MED | HIGH | [`installed.rs:243`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/state/installed.rs#L243-L258) |
| [A-07](#a-07) | Empty renders can invent or orphan installed copies | Correctness | High | M | MED | HIGH | [`update.rs:476`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/distribution/update.rs#L476-L487) |
| [A-08](#a-08) | A later target error can leave an untracked partial install | Correctness | High | M | MED | HIGH | [`install.rs:858`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/distribution/install.rs#L858-L903) |
| [A-12](#a-12) | Configured aliases and command-line aliases disagree | Correctness | High | M | MED | HIGH | [`add.rs:191`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/distribution/add.rs#L191-L204) |
| [A-14](#a-14) | Collision checks miss manifests and file-versus-directory conflicts | Correctness | High | M | MED | HIGH | [`router/mod.rs:169`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/router/mod.rs#L169-L222) |
| [A-15](#a-15) | Build preview omits copied assets and hides read errors | Correctness | High | M | LOW | HIGH | [`router/mod.rs:485`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/router/mod.rs#L485-L552) |
| [A-22](#a-22) | Inline harness templates can silently lose required values | Correctness | High | M | MED | HIGH | [`validator/mod.rs:263`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/validator/mod.rs#L263-L278) |
| [F-01](#f-01) | The GitHub CLI fallback can interrupt refresh and ignore the selected protocol | Dependencies | Medium | S | MED | HIGH | [`network.rs:568`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/distribution/network.rs#L568-L605) |
| [G-05](#g-05) | Recovery messages can steer users toward overwrite or invalid commands | Tooling and DX | Medium | S | LOW | HIGH | [`add.rs:274`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/distribution/add.rs#L274-L281) |
| [H-06](#h-06) | Agent guidance omits a publication consequence and live-state ownership | Documentation | Medium | S | LOW | HIGH | [`release.yml:111`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/.github/workflows/release.yml#L111-L125) |
| [A-02](#a-02) | Update preview and rejected first add can initialize state | Correctness | Medium | S | LOW | HIGH | [`installed.rs:283`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/state/installed.rs#L283-L297) |
| [A-28](#a-28) | Ordinary write errors can leave temporary siblings behind | Correctness | Medium | S | LOW | HIGH | [`write.rs:25`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/router/write.rs#L25-L44) |
| [A-31](#a-31) | An empty home setting can change the selected local source | Correctness | Medium | S | LOW | HIGH | [`source.rs:233`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/distribution/source.rs#L233-L249) |
| [A-29](#a-29) | Equivalent skill selectors disagree under `add --all` | Correctness | Medium | S | MED | HIGH | [`install.rs:356`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/distribution/install.rs#L356-L378) |
| [A-21](#a-21) | Scaffolding a valid numeric skill produces invalid input | Correctness | Medium | S | LOW | HIGH | [`skill.rs:63`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/scaffold/skill.rs#L63-L76) |
| [A-19](#a-19) | Enumeration order changes manifests and override winners | Correctness | Medium | S | LOW | HIGH | [`loader/project.rs:89`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/loader/project.rs#L89-L99) |
| [A-17](#a-17) | A manifest without both path fields disappears before JSON validation | Correctness | Medium | S | MED | HIGH | [`paths.rs:64`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/router/paths.rs#L64-L70) |
| [A-25](#a-25) | Losing branch metadata turns a tracking install into a pin | Correctness | Medium | S | LOW | HIGH | [`install.rs:226`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/distribution/install.rs#L226-L254) |
| [E-01](#e-01) | Macro overrides can change the harness identity seen by a template | Architecture | Medium | S | MED | HIGH | [`context.rs:137`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/engine/context.rs#L137-L168) |
| [H-02](#h-02) | Published compliance claims exceed the rendered-header checks | Documentation | Medium | S | LOW | HIGH | [`home.html:107`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/site/layouts/home.html#L107-L115) |
| [H-01](#h-01) | The main examples teach configuration the loader rejects | Documentation | Medium | S | LOW | HIGH | [`quickstart/SKILL.md:23`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/examples/skills/quickstart/SKILL.md#L23-L25) |
| [G-07](#g-07) | Verbose output describes different inputs from the renderer | Tooling and DX | Medium | S | LOW | HIGH | [`cli.rs:1023`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/cli.rs#L1023-L1035) |
| [H-05](#h-05) | A capability mismatch skips a build pair but aborts an install | Documentation | Medium | S | LOW | HIGH | [`skill-yaml.md:89`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/site/content/docs/reference/skill-yaml.md#L89) |
| [D-03](#d-03) | Several tests pass when the behavior under test is absent | Verification | Medium | S | LOW | HIGH | [`cli.rs:1181`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/cli.rs#L1181-L1197) |
| [G-08](#g-08) | Unexplained and obsolete lint exceptions are easy to copy | Tooling and DX | Medium | S | LOW | HIGH | [`update.rs:542`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/distribution/update.rs#L542-L553) |
| [E-02](#e-02) | Temporary source workspaces survive ordinary error returns | Architecture | Medium | S | LOW | HIGH | [`install.rs:971`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/distribution/install.rs#L971-L1015) |
| [G-01](#g-01) | The local CI helper can fail on first setup | Tooling and DX | Medium | S | LOW | HIGH | [`ci-check.sh:18`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/scripts/ci-check.sh#L18-L40) |
| [F-04](#f-04) | The same Hugo version can select different build bytes | Dependencies | Medium | S | LOW | HIGH | [`deploy-site.yml:31`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/.github/workflows/deploy-site.yml#L31-L44) |
| [F-03](#f-03) | The launcher’s runtime prerequisites are easy to miss | Dependencies | Medium | S | LOW | HIGH | [`README.md:11`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/README.md#L11-L24) |
| [G-04](#g-04) | The current validator cannot examine the legacy product layout | Tooling and DX | Medium | M | MED | HIGH | [`constitution.yaml:1`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/.constitution/constitution.yaml#L1-L8) |
| [A-11](#a-11) | A repository-root skill changes identity across commands | Correctness | Medium | M | MED | HIGH | [`install.rs:292`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/distribution/install.rs#L292-L344) |
| [A-10](#a-10) | Installation loses source group variables | Correctness | Medium | M | MED | HIGH | [`loader/project.rs:68`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/loader/project.rs#L68-L98) |
| [A-23](#a-23) | Equivalent template lookups receive different validation | Correctness | Medium | M | MED | HIGH | [`variables.rs:28`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/validator/variables.rs#L28-L49) |
| [A-18](#a-18) | Project discovery can silently omit deeply nested skills | Correctness | Medium | M | MED | HIGH | [`loader/project.rs:54`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/loader/project.rs#L54-L101) |
| [D-01](#d-01) | The custom harness lifecycle test skips the update it claims to check | Verification | Medium | M | MED | HIGH | [`distribution.rs:808`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/tests/distribution.rs#L808-L851) |
| [D-02](#d-02) | Manifest tests prove JSON generation but leave discovery unproven | Verification | Medium | M | MED | HIGH | [`claude.yaml:13`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/builtin_harnesses/claude.yaml#L13-L26) |
| [A-16](#a-16) | A skipped skill can acquire new manifest metadata | Correctness | Medium | M | MED | HIGH | [`cli.rs:535`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/cli.rs#L535-L541) |
| [A-20](#a-20) | Nested asset discovery disagrees with copying and state | Correctness | Medium | M | MED | HIGH | [`loader/project.rs:260`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/loader/project.rs#L260-L289) |
| [G-06](#g-06) | Runtime diagnostics lose the failing template and the repair hint | Tooling and DX | Medium | M | LOW | HIGH | [`engine/mod.rs:80`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/engine/mod.rs#L80-L88) |
| [D-04](#d-04) | Parallel tests share the process environment and working directory | Verification | Medium | M | LOW | HIGH | [`paths.rs:310`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/router/paths.rs#L310-L355) |
| [D-09](#d-09) | Interruption and interactive decisions lack decisive end-to-end evidence | Verification | Medium | M | LOW | HIGH | [`EPIC-D-safety.yaml:45`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/.constitution/tasks/completed/EPIC-D-safety.yaml#L45-L51) |
| [D-05](#d-05) | The launcher’s public contract lacks a contribution check | Verification | Medium | M | LOW | HIGH | [`cli.mjs:221`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/npm/bin/cli.mjs#L221-L248) |
| [D-10](#d-10) | Pull requests can pass without building the documentation site | Verification | Medium | M | LOW | HIGH | [`deploy-site.yml:3`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/.github/workflows/deploy-site.yml#L3-L7) |
| [A-27](#a-27) | Simultaneous first launches share temporary files | Correctness | Medium | M | LOW | HIGH | [`cli.mjs:146`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/npm/bin/cli.mjs#L146-L152) |
| [D-06](#d-06) | Release versions and host coverage rely on manual cross-checks | Verification | Medium | M | LOW | HIGH | [`release.yml:13`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/.github/workflows/release.yml#L13-L36) |
| [C-01](#c-01) | One upstream repository still costs one remote probe per skill | Performance | Medium | M | LOW | HIGH | [`update.rs:39`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/distribution/update.rs#L39-L59) |
| [C-02](#c-02) | Preflight retains asset bytes per harness and renders again | Performance | Medium | M | MED | HIGH | [`install.rs:482`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/distribution/install.rs#L482-L544) |
| [C-03](#c-03) | Validation repeats parsing, discovery and error scans | Performance | Medium | M | LOW | HIGH | [`validator/mod.rs:179`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/validator/mod.rs#L179-L188) |
| [E-03](#e-03) | Build, add and update each decide file ownership differently | Architecture | Medium | L | HIGH | HIGH | [`router/mod.rs:169`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/router/mod.rs#L169-L222) |
| [G-02](#g-02) | The developer shell always selects Linux AMD64 Hugo | Tooling and DX | Medium | S | LOW | HIGH | [`devenv.nix:7`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/devenv.nix#L7-L22) |
| [A-26](#a-26) | Short commit identifiers are sent as complete fetch references | Correctness | Medium | S | MED | MED | [`network.rs:176`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/distribution/network.rs#L176-L190) |
| [A-30](#a-30) | A subprocess deadline can expire while output readers are still waiting | Correctness | Medium | M | MED | MED | [`network.rs:461`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/distribution/network.rs#L461-L502) |
| [D-07](#d-07) | The mobile navigation state can outlive the mobile layout | Verification | Medium | S | LOW | MED | [`docs/baseof.html:17`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/site/layouts/docs/baseof.html#L17-L50) |
| [F-02](#f-02) | The dependency inventory omits two direct packages | Dependencies | Low | S | LOW | HIGH | [`Cargo.toml:15`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/Cargo.toml#L15-L36) |
| [E-04](#e-04) | An unused harness re-export obscures module ownership | Architecture | Low | S | LOW | HIGH | [`types/harness.rs:15`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/types/harness.rs#L15-L20) |
| [H-04](#h-04) | The site rewrite removed parts of the editor setup contract | Documentation | Low | S | LOW | HIGH | [`EPIC-M-published-json-schemas.yaml:147`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/.constitution/tasks/completed/EPIC-M-published-json-schemas.yaml#L147-L159) |
| [I-01](#i-01) | The archived Cargo publication criterion lacks delivery evidence | Product direction | Low | S | LOW | HIGH | [`EPIC-H-release-readiness.yaml:180`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/.constitution/tasks/completed/EPIC-H-release-readiness.yaml#L180-L203) |
| [G-03](#g-03) | The Pages deployment drops its environment link | Tooling and DX | Low | S | LOW | HIGH | [`deploy-site.yml:51`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/.github/workflows/deploy-site.yml#L51-L59) |
| [D-08](#d-08) | The example server helper can block while waiting for readiness | Verification | Low | S | LOW | MED | [`with_server.py:63`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/examples/skills/webapp-testing/scripts/with_server.py#L63-L101) |

## Detailed findings

<a id="b-01"></a>

### [B-01] An empty removal filter expands to every harness

- **Evidence** — `src/cli.rs:162-172,343-350`, `src/distribution/mod.rs:53-68,107-118`, `src/distribution/remove.rs:62-75,85-99,162-166,179-197`, `tests/distribution.rs:949-991`
- **Impact** — A supplied `-H` consisting only of commas or whitespace becomes `None`. Removal interprets an empty filter as all installed harnesses. A scripted selection can therefore remove more copies than requested, including when confirmation is intentionally disabled.
- **Effort and risk** — S · LOW, restrict the change to destructive selection. **Confidence** — HIGH.
- **Fix sketch** — Preserve the distinction between omitted and explicitly empty input through parsing. Require a nonempty selection when a combined `-H` or `-a` removal filter was supplied, and return a usage error before opening state.
- **Decisive check** — Use two distinct installed directories. Exercise blank, comma-only, mixed valid and blank, and omitted filters. Only a valid subset or intentional all-selection may change the corresponding files and records.
- **Ownership and disposition** — SKP-I004 and the v0.4 shared flags. `b7de0a8` rounds 2, 3 and 7 preserve defaults for blank filters on list, update and add. Limit the stricter rule to removal. Preserve the documented `--all` confirmation rule.

<a id="a-01"></a>

### [A-01] A named update can miss the requested installation

- **Evidence** — `src/distribution/update.rs:169-191,245-256`, `src/state/installed.rs:78-85,215-222,353-360,627-671`, `src/distribution/mod.rs:124-144`, `site/content/docs/reference/cli.md:163-173`
- **Impact** — Project and user installs may share a name. The store sorts project records first. The named path takes the first name match across the entire store, then filters it. With both scopes present, `update NAME -g` can select nothing. A different project that sorts first can hide the current project too.
- **Effort and risk** — S · LOW, preserve the existing scope defaults. **Confidence** — HIGH.
- **Fix sketch** — Start from all records visible in the requested scope and root. Intersect with a deduplicated set of names and harnesses. Warn about genuinely absent names after selection.
- **Decisive check** — Install one name into two projects and user scope from a local Git fixture. Advance the source. Compare a named call with the equivalent unqualified selection under `-g`, `-p`, and the default. Check each tree and record.
- **Ownership and disposition** — SKP-I001 and SKP-I005. The full identity is explicit in `.constitution/tech-spec/data-models/installed.md:7` and commit `2164107`. Keep the accepted warning for an unknown name.

<a id="b-02"></a>

### [B-02] Removing one tracked file can erase its untracked siblings

- **Evidence** — `src/distribution/remove.rs:244-274,306-325,383-397,449-453,921-965`, `src/distribution/install.rs:944-966,1116-1129`, `site/content/docs/reference/directories.md:36`, `tests/distribution.rs:949-991`
- **Impact** — Once one recorded file is removed, cleanup may recursively delete its entire skill directory. When this cleanup runs, a personal note placed next to a tracked file after installation is lost too. Plain add also enumerates the whole destination asset directory when recording hashes, so an older local note can become tracked without being copied.
- **Effort and risk** — M · MED, preserve shared paths and legacy removal rules. **Confidence** — HIGH.
- **Fix sketch** — Record exactly the source-to-destination files actually acquired. Delete only recorded leaves with no remaining owner, then prune empty ancestors up to the skill root. Preserve existing containment and shared-directory checks. Flag uncertain legacy ownership for review because future tracking cannot reconstruct a previously adopted note’s origin.
- **Decisive check** — Place a local note before add and a second one afterward. Remove one shared harness and then the last. Repeat for a recorded legacy directory. Both notes must survive, and a fully managed empty tree should disappear.
- **Ownership and disposition** — SKP-I002 and SKP-I004. `c092b75` narrowed directory deletion to recorded locations. The mixed-content case remains despite that change. The file-level promise is explicit in `site/content/docs/reference/cli.md:142` and [issue 22](https://github.com/Tuvren/skillprism/issues/22).

<a id="b-03"></a>

### [B-03] Scaffolding can replace edited source files

- **Evidence** — `src/cli.rs:899-905,939-963`, `src/scaffold/project.rs:25-52`, `src/scaffold/skill.rs:60-115`, `src/scaffold/harness.rs:30-51`, `tests/integration.rs:721-758`
- **Impact** — The project retry guard protects an existing `skillprism.yaml`. In its absence, `init project` can replace README, ignore rules and the sample. Repeating `init skill` or `init harness` overwrites customized files without asking.
- **Effort and risk** — M · LOW, retain initialization in unrelated nonempty directories. **Confidence** — HIGH.
- **Fix sketch** — Enumerate intended destinations, check for alternate entry templates and refuse overlaps before creating anything, then use exclusive creation for each new file. Identify the conflicting path and how to choose another name or output directory.
- **Decisive check** — Edit each scaffold type and retry. Include a target containing only a README, a late sample-file conflict, an existing alternate `SKILL.md.j2`, a directory with only unrelated files and a previously initialized project. Compare full byte inventories before and after refusal.
- **Ownership and disposition** — NFC-05, SKP-E002–E004 and the existing project follow-up in `.constitution/tasks/completed/EPIC-J-init-default-harnesses.yaml:107-115`. Extend that disposition. Preserve the separate interactive selection ruling.

<a id="b-04"></a>

### [B-04] Ordinary assets bypass overwrite consent and atomic replacement

- **Evidence** — `src/router/mod.rs:349-376,418-429`, `src/router/write.rs:25-42,73-102`, `src/distribution/install.rs:778-789,895-903,944-965,1213-1228`, `src/router/overwrite.rs:159-181`, `site/content/docs/reference/cli.md:22,102-105`
- **Impact** — A new primary file alongside an existing guide reaches a direct file copy. Build and both add formats can replace the guide without a decision, including under `add --yes`. A copy interruption can also leave incomplete final bytes. The primary-file refusal tests do not exercise this case.
- **Effort and risk** — M · MED, retain modes, deduplication and the two source-copy policies. **Confidence** — HIGH.
- **Fix sketch** — Apply the same per-path decision to regular assets and stage accepted copies beside their destinations before rename. Carry modes across the copy and deduplicate shared outputs. Keep the distinct build and distribution treatment of source links.
- **Decisive check** — Use an old guide with an absent primary. Check noninteractive refusal, an interactive decline, an explicit force and an interrupted copy. Compare old or complete new bytes and executable permissions. Include two harnesses sharing an install path.
- **Ownership and disposition** — NFC-05, SKP-B004, SKP-D002, SKP-I002 and ADR-0005:18. ADR-0008:62 allows separate copy logic. The obligation is consistent behavior for each file, with already completed renames preserved.

<a id="a-03"></a>

### [A-03] An asset update can overwrite files absent from the preview

- **Evidence** — `src/distribution/update.rs:930-999,1023-1083`, `src/distribution/install.rs:1195-1228`, `.constitution/tasks/completed/EPIC-I-distribution.yaml:320-342`
- **Impact** — Suppose the user edits guide A locally and upstream only changes guide B. The diff reports B. After directory approval or force, applying the update copies the entire source directory, replacing A as well. Deletion errors are discarded, so state can also forget a retired file that is still present.
- **Effort and risk** — M · MED, retain per-file hashing and intentional local edits. **Confidence** — HIGH.
- **Fix sketch** — Compute changed, unchanged and retired leaves once. Preview and apply that same set, preserving the stored baseline for declined or failed work. Record a deletion only after success or verified absence.
- **Decisive check** — On a two-file Git fixture, change A locally and B upstream. Compare the preview’s path set with the applied byte changes, including a binary file, a declined change and a failed deletion. Repeat for plain and rendered installs.
- **Ownership and disposition** — SKP-I005 specifies stored-hash comparison per file. Keep that definition. `b7de0a8` round 5 fixed unchanged directories, leaving mixed directories exposed.

<a id="a-04"></a>

### [A-04] Asset pruning can delete a sidecar still required by the harness

- **Evidence** — `src/distribution/install.rs:796-815`, `src/distribution/update.rs:635-705,925-961,1037-1047,1181-1185`, `site/content/docs/reference/harness.md:128-136`
- **Impact** — A custom harness writes `references/info.yaml` beside a copied guide. Update records the sidecar, then passes only extra rendered template paths to asset cleanup. The existing sidecar is absent from the copied source set, so preview calls it removed and a forced or approved update can unlink it while retaining its hash.
- **Effort and risk** — M · MED, coordinate shared physical directories. **Confidence** — HIGH.
- **Fix sketch** — Compute the union of all current generated and copied leaves across the physical destination before classifying retirements. Include sidecars, shared owners and conditional extra output.
- **Decisive check** — Advance a local Git source by changing only the skill body. Apply with force after preview. Verify that the sidecar stays out of the removal list, survives on disk and has the recorded hash. Repeat with a changed sidecar and reversed harness order.
- **Ownership and disposition** — SKP-I005 and CAP-004. `b7de0a8` round 18 acknowledged sidecars that disappear upstream. This case deletes an output still requested by the active definition.

<a id="a-05"></a>

### [A-05] A partial update can mark an older copy current

- **Evidence** — `src/distribution/update.rs:235-238,288-293,353-355,370-371,386-396,439-444,476-487,520-538,781-799,863-873,1181-1193`, `src/state/installed.rs:145-167`
- **Impact** — A filtered or declined update can retain old file hashes and still advance the record-wide `resolvedRef`. Update Claude from A to B, then select OpenCode at B. The SHA shortcut declares the entire skill current before checking OpenCode. A declined change can be skipped the same way. Declining a change preserves existing ownership.
- **Effort and risk** — M · MED, distinguish shared destinations from separate installs. **Confidence** — HIGH.
- **Fix sketch** — Make the shortcut valid only when all installed destinations are known current. Initially invalidate the shared shortcut on partial success. If per-target versions are needed, define an explicit state migration and one policy for physically shared targets.
- **Decisive check** — With two independent targets, apply B to one, then the other at the same upstream revision. Repeat with a decline and retry. Once completeness is proven, verify a true no-op still avoids cloning. The timestamp should only change for applied work.
- **Ownership and disposition** — SKP-I001 and SKP-I005. The preserved-hash intent is recorded in `b7de0a8` rounds 2 and 7. Existing `tests/distribution.rs:525-613` establishes a normal update without this transition.

<a id="a-09"></a>

### [A-09] Installing a project can install its old build first

- **Evidence** — `src/distribution/install.rs:285-350,471-475,628-678,884-903`, `src/distribution/add.rs:80-86,131-135`, `src/router/overwrite.rs:159-169`, `site/content/docs/explanation/source-dist-and-installed.md:10-14`, `tests/integration.rs:609-672`, `CHANGELOG.md:72-73`
- **Impact** — After a two-harness build, `add . --list` can discover two `dist` copies and the authored skill. With the default `skills_dir`, `dist` sorts first. An install may persist a plain generated copy, then fail on the next differing copy. The current scaffold test uses equivalent content, which can be deduplicated.
- **Effort and risk** — M · MED, retain support for standalone and mixed-format repositories. **Confidence** — HIGH.
- **Fix sketch** — Recognize project roots, use their declared `skills_dir` and exclude their generated output from implicit discovery. Keep explicit paths and generic repositories working. Detect ambiguous source identities before writing.
- **Decisive check** — Use the varying-body example at `site/content/docs/how-to/vary-output-per-harness.md:28-55`. Compare the listing before and after building, edit the source, install one harness and assert one current rendered record. Repeat with a custom `skills_dir` and a plain sibling.
- **Ownership and disposition** — SKP-A003/I002/I005, [issue 21](https://github.com/Tuvren/skillprism/issues/21) and [issue 22](https://github.com/Tuvren/skillprism/issues/22). Preserve the compiler and installer split.

<a id="a-13"></a>

### [A-13] Unattended add can include unselected custom definitions

- **Evidence** — `src/distribution/add.rs:183-220,373-382`, `src/registry/mod.rs:160-179`, `src/cli.rs:120-122,302-313`, `site/content/docs/reference/cli.md:90`, `CHANGELOG.md:23`
- **Impact** — When flags and the project harness list are absent or empty, `--all` falls back to every registered id. An experimental custom harness present on disk becomes a live target despite the documented built-in default.
- **Effort and risk** — S · LOW, keep explicit and configured custom choices. **Confidence** — HIGH.
- **Fix sketch** — Select built-in ids for the noninteractive fallback, resolving deliberate replacements by exact id. Keep the full registry available for explicit selection and the interactive chooser.
- **Decisive check** — Provide an empty configured list and one additional custom definition. Compare `--all`, an explicit custom selection and a nonempty configured selection. Check paths and recorded ids.
- **Ownership and disposition** — SKP-I008/I010 and the fallback documented in [pull request 45](https://github.com/Tuvren/skillprism/pull/45). Preserve the distinction between selecting all skills and selecting all targets.

<a id="b-06"></a>

### [B-06] Failed project discovery can change the default live install scope

- **Evidence** — `src/distribution/mod.rs:149-173`, `src/distribution/add.rs:89-108,144-159,200-211,309-334`, `src/types/error.rs:22-32`, `src/cli.rs:302-313`, `site/content/docs/reference/cli.md:90-92`
- **Impact** — Add discards the error returned by project discovery. Failure to [obtain the working directory](https://doc.rust-lang.org/std/env/fn.current_dir.html) becomes indistinguishable from confirmed absence. The marker lookup also [converts errors to false](https://doc.rust-lang.org/std/path/struct.Path.html#method.exists). When prompting is suppressed and scope is omitted, lookup failure can select user scope or a different ancestor. A later parsing failure in an already discovered project is a different branch.
- **Effort and risk** — S · MED, keep success outside a project when absence is established. **Confidence** — HIGH.
- **Fix sketch** — Represent found, genuinely absent and failed lookup separately. Use a fallible marker check. Propagate unexpected errors before choosing a default or opening state. Continue to honor deliberate no-project and explicit-scope behavior.
- **Decisive check** — Use an absolute fixture source with `-H claude --yes`, no scope flag, and working isolated user paths. Compare a valid project, genuine absence, a failed working-directory lookup and indeterminate marker metadata. Require the documented defaults for the first two and no install or state changes on unresolved scope.
- **Ownership and disposition** — SKP-I002/I008, NFC-04 and the default described in `site/content/docs/reference/cli.md:92`. The HTML’s environment inventory prompted this check. A-13 concerns which harnesses are selected after scope is known.

<a id="h-03"></a>

### [H-03] The migration guide can prompt unnecessary manual deletion

- **Evidence** — `site/content/docs/how-to/move-pre-0-4-installs.md:8-10,18-34`, `src/distribution/update.rs:272-294,476-487,747-758`, `src/distribution/remove.rs:383-397,434-453,599-614,921-984`, `src/distribution/list.rs:64-91`, `CHANGELOG.md:61`, `src/state/installed.rs:283-297,417-425`
- **Impact** — The guide says an update leaves only new files in state and directs the reader to delete older directories themselves. A same-ref update can skip the move entirely. A changed-ref update preserves entries outside the current prefixes, and remove can still act on recorded legacy files. The list table does not show individual file paths. `CHANGELOG.md:61` also describes two JSON stores, but even the [v0.2.0 implementation](https://github.com/Tuvren/skillprism/blob/405b7fe2abc2fa30d31a20e7fc0f07403c08a0b1/src/state/installed.rs#L283-L297) used a single YAML store.
- **Effort and risk** — S · LOW, correct guidance before changing cleanup policy. **Confidence** — HIGH.
- **Fix sketch** — Correct the historical store description and explain both update paths and how to distinguish managed from personal files. Avoid recommending removal of a whole directory when ownership is uncertain. Tie migration guidance to a verified inventory and the mixed-content fix in B-02.
- **Decisive check** — Start from a pre-0.4 fixture with a recorded old path, an untracked neighbor and a shared modern path. Exercise both same-ref and changed-ref updates. Compare the guide’s promised state after each operation.
- **Ownership and disposition** — SKP-I004/I005/I007, `c092b75` and `site/content/docs/reference/directories.md:36`. Keep the deliberate behavior of leaving earlier copies on update.

<a id="a-24"></a>

### [A-24] A matching ref suffix can suppress a real update

- **Evidence** — `src/distribution/network.rs:193-214`, `src/distribution/update.rs:288-310`
- **Impact** — The no-change shortcut takes the first SHA returned for a bare name. [Git’s `ls-remote` pattern rules](https://git-scm.com/docs/git-ls-remote) allow a suffix match. For `main`, a row for `archive/main` at the installed revision can precede the changed branch and falsely report success.
- **Effort and risk** — S · LOW, ambiguity should fall back to fetching. **Confidence** — HIGH.
- **Fix sketch** — Check the exact advertised ref and its kind. Use the fast path only when the intended commit is unambiguous. Fall back to normal fetch if unsure.
- **Decisive check** — Use a local remote with `archive/main` at A and `main` at B. Assert a change is applied regardless of row order. Include a same-name branch and tag and a genuinely unchanged branch.
- **Ownership and disposition** — SKP-I005 and ADR-0008. `b7de0a8` round 15 accepts an extra fetch for annotated tags. Skipping a changed branch has a different consequence.

<a id="b-05"></a>

### [B-05] Declining a file overwrite during add can transfer ownership

- **Evidence** — `src/distribution/install.rs:791-794,915-926,1098-1113`, `src/router/mod.rs:372-377,432-440`, `src/distribution/add.rs:110-112,131-138`, `src/state/installed.rs:243-251`
- **Impact** — The initial install confirmation exits cleanly on refusal. The plain path hashes a declined primary, and the rendered path returns the primary path even after a skip. Add saves the proposed source with those existing bytes. A later remove may delete a file the user declined to replace, or an older installation may acquire the wrong source.
- **Effort and risk** — M · MED, preserve an existing installation’s baseline on a retry. **Confidence** — HIGH.
- **Fix sketch** — Return an explicit outcome for each path. Distinguish a same-command identical write from a declined foreign file and a retained owned file. Keep the previous record on refusal. Require separate consent to adopt unrelated bytes.
- **Decisive check** — Through a terminal, decline a primary on a fresh destination containing a personal file, then on an install owned by another source. Check status text, record provenance and subsequent removal for plain and rendered formats.
- **Ownership and disposition** — SKP-I002/I004 and [issue 22](https://github.com/Tuvren/skillprism/issues/22). `b7de0a8` round 2 deliberately kept a baseline. The newer file-ownership promise changes the consequence of treating that baseline as permission to delete.

<a id="a-06"></a>

### [A-06] Re-adding one harness forgets the others

- **Evidence** — `src/distribution/add.rs:128-138`, `src/distribution/install.rs:1088-1113`, `src/state/installed.rs:215-222,243-258`, `src/distribution/remove.rs:179-197`, `tests/distribution.rs:856-886`
- **Impact** — Install the same source for Claude, then add it separately for OpenCode in the same scope. The second directory can be written without touching the first. Its new record replaces the entire identity, so the first directory stays live while list, update and remove lose it.
- **Effort and risk** — M · MED, one record cannot represent conflicting source histories. **Confidence** — HIGH.
- **Fix sketch** — Merge ownership for compatible repeated additions. Before writing, explicitly resolve a same-name change of origin or revision that the existing record cannot represent. Keep the name, scope and project key.
- **Decisive check** — Add the same skill twice with disjoint destinations. Select each through list and remove, and compare the remaining hashes after each action. Repeat with an incompatible second origin and require an explicit outcome.
- **Ownership and disposition** — SKP-I001–I004 and `.constitution/tech-spec/data-models/installed.md:7`. A multi-target add in one command is a separate, already covered path.

<a id="a-07"></a>

### [A-07] Empty renders can invent or orphan installed copies

- **Evidence** — `src/engine/mod.rs:135-137`, `src/distribution/install.rs:349-350,769-773,818-828,1108-1112`, `src/distribution/update.rs:476-487,520-538,609-613,747-758,876-895`, `src/distribution/add.rs:131-138,285-300`, `src/distribution/remove.rs:265-274,321-325,383-397`, `tests/rendered_templates.rs:197-282`
- **Impact** — Fresh add can persist the full requested harness list with zero files. On update, the old files under the selected prefix are dropped before a newly empty result is skipped. Existing bytes stay live but can become unreachable by remove. A vanished asset directory also loses its individual file records. If a tracked primary remains, recursive removal can still reach that directory.
- **Effort and risk** — M · MED, clearing a file is a separate product decision. **Confidence** — HIGH.
- **Fix sketch** — Separate requested, emitted and previously owned outputs. Avoid reporting a new empty install as delivered. Retain prior ownership on omission until an explicit, previewable retirement policy applies. Report stale compile output on incremental builds if it is retained.
- **Decisive check** — Exercise absent → empty, output → empty, mixed harnesses, disappearance of a whole asset directory, and subsequent removal. Compare `list`, state, preview and disk. Also rebuild a nonempty `dist` tree with a newly false condition.
- **Ownership and disposition** — SKP-I002/I005 and `CHANGELOG.md:7`. Preserve the v0.6 omission rule. The acknowledged vanished-sidecar limitation in `b7de0a8` round 18 now also affects a whole disabled pair. A blanket cleanup of old output has no mandate.

<a id="a-08"></a>

### [A-08] A later target error can leave an untracked partial install

- **Evidence** — `src/distribution/add.rs:131-135,191-204`, `src/distribution/install.rs:321-350,751-789,858-903`, `src/router/overwrite.rs:170-176`, `src/distribution/remove.rs:95-102`, `src/registry/mod.rs:140-156`
- **Impact** — Plain add resolves each harness immediately before writing it. A valid first target followed by an unknown id can write the first file and fail before the per-skill callback records it. A later noninteractive overwrite refusal under `--yes` can also follow an earlier write. Remove performs a whole batch of deletions before its single state save.
- **Effort and risk** — M · MED, preserve completed skills on later failure. **Confidence** — HIGH.
- **Fix sketch** — Resolve the complete selection and preflight deterministic conflicts per skill before mutation. Preserve an accurate record of completed operations if a later I/O step fails. Preflight removal dependencies and checkpoint successful removals.
- **Decisive check** — Select one valid and one unknown target for a plain skill, then a later pre-existing target under `--yes`. Force a separate failure on the second of two removals. Compare the resulting managed files and persisted records, including the earlier successful skill.
- **Ownership and disposition** — SKP-I002/I004, ADR-0005 and `b7de0a8` round 4. Keep incremental durability. The per-skill render preflight at `src/distribution/install.rs:482-544` already covers deterministic second-harness template failures.

<a id="a-12"></a>

### [A-12] Configured aliases and command-line aliases disagree

- **Evidence** — `src/cli.rs:405-432,472-477,832-834`, `src/registry/mod.rs:96-104,128-156,185-190`, `src/distribution/add.rs:191-204`, `src/distribution/install.rs:858-872,1108`, `src/distribution/mod.rs:78-101,137-144`, `src/resolver/mod.rs:91-99`, `src/distribution/list.rs:32-33,54-59`, `src/distribution/remove.rs:62-63,185-196`, `src/distribution/update.rs:166,191`, `src/router/mod.rs:176-183,215-222`
- **Impact** — Configured `droid` can write Factory files but persist `droid`. Both alias and canonical filters then look for `factory` and miss it. A configured alias plus its canonical id can collide on build while flags deduplicate. With no skills, an unknown configured id never reaches the resolver.
- **Effort and risk** — M · MED, protect exact custom ids and historical records. **Confidence** — HIGH.
- **Fix sketch** — Use one exact-id-first normalization and resolution step before pairing or persisting. Reconcile old raw records using their actual paths when the alias is ambiguous. Keep truly empty project lists valid.
- **Decisive check** — Compare YAML and explicit flags for `droid`, `factory`, both, and an exact custom `droid` through build, validate and all four lifecycle commands. Check a misspelled id with zero skills and preserve literal list filtering with unrelated invalid overrides.
- **Ownership and disposition** — SKP-A004/B001, `c092b75`, `site/content/docs/reference/project-config.md:22-24` and `tests/distribution.rs:143-223`. The v0.4 alias decision remains authoritative.

<a id="a-14"></a>

### [A-14] Collision checks miss manifests and file-versus-directory conflicts

- **Evidence** — `src/cli.rs:513-517,535-541,593-600,633-648`, `src/router/mod.rs:169-222,240-258,271-289,461-474`, `src/router/paths.rs:64-96`, `src/engine/mod.rs:135-143,238-243,270-274`, `tests/rendered_templates.rs:287-302`
- **Impact** — The equality map omits aggregate manifests and required directory prefixes. A manifest targeting a skill’s generated `index.json` can replace it under force. A root `notes.j2` produces a file at `notes` while `notes/guide.md` requires a directory. That conflict can fail after earlier writes. Separately, an empty conditional `ref.md.j2` can block a valid copied `ref.md` even though no generated leaf exists.
- **Effort and risk** — M · MED, reserve deployment paths only after actual output is known. **Confidence** — HIGH.
- **Fix sketch** — Retain early structural checks for unconditional conflicts. After rendering and aggregation, check every emitted destination and its required directories before either preview or write. Preserve the distinct live-install rule that permits identical shared bytes.
- **Decisive check** — Use a custom manifest sharing a generated path, a file-versus-directory conflict and an omitted template beside a static file. For the first two require both producers in the error and identical before/after inventories under preview and force. For the third, obtain a decision on whether an omitted template reserves the path and lock in that choice.
- **Ownership and disposition** — SKP-D006 requires a pre-render check at `.constitution/tasks/completed/EPIC-D-safety.yaml:135-146`. The first two cases violate the before-write promise at `site/content/docs/reference/cli.md:34`. `CHANGELOG.md:7,13-17` adds conditional output without settling reservation precedence.

<a id="a-15"></a>

### [A-15] Build preview omits copied assets and hides read errors

- **Evidence** — `src/router/mod.rs:418-429,485-552,557-570`, `src/router/diff.rs:20-25,118-120`, `src/cli.rs:573-578,602-608,767-775`, `src/distribution/update.rs:1198-1204`, `tests/integration.rs:948-993`
- **Impact** — An asset-only edit can yield zero changed files, even though a forced build writes new bytes. The preview never compares those assets, and verbose write counts omit them. For generated text destinations, converting every read error into absence mislabels unreadable or non-UTF-8 files as new.
- **Effort and risk** — M · LOW, keep the preview display-oriented. **Confidence** — HIGH.
- **Fix sketch** — Use the same emitted inventory for preview, prompts and counts. Compare binary assets as bytes with an explicit change marker. Treat only an absent file as new. Identify read failures and document the colored display format.
- **Decisive check** — Snapshot a populated tree, edit just a copied text file and a binary file, then preview and apply. Require unchanged bytes after preview and agreement between predicted and actual changes. Include an existing non-UTF-8 destination.
- **Ownership and disposition** — SKP-C001, CAP-015 and `.constitution/architecture/flows/flow-diff-output.md:32-46`. Preserve the source’s explicit display-only intent. `site/content/docs/reference/cli.md:32` should avoid suggesting a patch-compatible stream.

<a id="a-22"></a>

### [A-22] Inline harness templates can silently lose required values

- **Evidence** — `src/validator/mod.rs:253-278,296-335`, `src/engine/mod.rs:250-293`, `src/engine/helpers.rs:26-34`, `src/router/manifest.rs:24-38`, `.constitution/architecture/resilience.md:7-10`
- **Impact** — The validator visits main and extra disk templates. It never visits inline sidecar and manifest bodies. In a text sidecar, `Owner {{ missing_owner }}` remains nonempty with a blank owner. A missing interpolation inside JSON quotes can similarly pass the JSON check. MiniJinja 2.21 defaults to [lenient printing](https://docs.rs/minijinja/2.21.0/minijinja/enum.UndefinedBehavior.html).
- **Effort and risk** — M · MED, retain intentional optional values. **Confidence** — HIGH.
- **Fix sketch** — Use the same parse and reference pass for all active template origins. Carry the harness definition location and field into the diagnostic. Make a deliberate distinction between an unknown key and an allowed absent optional field.
- **Decisive check** — Put a missing variable and a missing macro in each inline origin. Require diagnostics identifying the origin and no build or preview output. Exercise add for a sidecar. Include absent optional metadata and intentional empty output as controls.
- **Ownership and disposition** — CAP-006, NFC-04 and SKP-B002. This can be checked without rendering during validate. Keep ADR-0002, OD-01 and the separate SKP-L005 deferral.

<a id="f-01"></a>

### [F-01] The GitHub CLI fallback can interrupt refresh and ignore the selected protocol

- **Evidence** — `src/distribution/network.rs:32-33,41-44,133-164,486-491,568-605`, `.constitution/tech-spec/adrs/ADR-0008-network-layer-for-distribution.md:38-46,65-70`
- **Impact** — After a GitHub HTTPS authentication failure, the optional status probe tries to kill the subprocess after five seconds. [GitHub CLI 2.108.0](https://github.com/cli/cli/releases/tag/v2.108.0) changed new-login defaults in December. The [status manual](https://cli.github.com/manual/gh_auth_status) warns that abrupt interruption during automatic refresh may require signing in again. That risk depends on the timeout overlapping a refresh. No account loss was observed. The code also infers SSH from a [label printed for both protocols](https://github.com/cli/cli/blob/v2.108.0/pkg/cmd/auth/status/status.go#L90-L98). A missing optional client can be reported as required.
- **Effort and risk** — S · MED, keep compatibility with older optional clients. **Confidence** — HIGH.
- **Fix sketch** — Remove dependence on human-readable status or use a supported non-refreshing check with older-client handling. Let [the clone command](https://cli.github.com/manual/gh_repo_clone) honor configured transport. Retain the final SSH fallback. Keep the missing-client information requested in `b7de0a8` round 7 as an optional-client hint alongside the primary failure.
- **Decisive check** — Use synthetic process responses for both protocols, an absent optional client, successful and failed SSH fallback, slow status and older versions. Check the command sequence and message without contacting an account. Preserve local Git success cases and test the deadline boundary in A-30.
- **Ownership and disposition** — ADR-0008 and SKP-I002. The new upstream behavior changes the premise of the July probe. Keep Git as the required remote dependency and the authorized fallback ordering.

<a id="g-05"></a>

### [G-05] Recovery messages can steer users toward overwrite or invalid commands

- **Evidence** — `src/distribution/add.rs:80-89,107-116,166-174,231-238,274-281`, `src/distribution/install.rs:110-114`, `src/distribution/update.rs:116-140`, `src/distribution/remove.rs:123-124`, `src/cli.rs:77-82,116-142`, `src/router/overwrite.rs:170-176`
- **Impact** — A noninteractive add can reach advice to use `--force` merely to skip confirmation, even though that also permits replacement. A missing source skill suggests `list` on a source, which only reads installed records. Update points at `completions` for harness ids and a bare `remove` without a selection.
- **Effort and risk** — S · LOW, keep existing flag meanings. **Confidence** — HIGH.
- **Fix sketch** — Teach the narrow working recovery. For add, prefer explicit scope, harnesses and `--yes`, with replacement explained separately. Use `add <source> --list` for discovery, show available harness ids and include the actual name and scope when discussing removal.
- **Decisive check** — Run each suggested safe recovery against fixtures in a clean child process. Confirm the selection is correct, help is actionable, and a pre-existing primary is retained. Pair this with B-04 for assets.
- **Ownership and disposition** — SKP-H004, SKP-I008 and ADR-0007. `c092b75` introduced a safer no-prompt option. Preserve the different `update -y` contract.

<a id="h-06"></a>

### [H-06] Agent guidance omits a publication consequence and live-state ownership

- **Evidence** — `AGENTS.md:9-28,53-103`, `.github/workflows/release.yml:3-7,111-125,132-163`, `src/main.rs:17-27,43-62`, `src/cli.rs:274-371,791-804,836-857`, `CHANGELOG.md:55-56,63`, `src/router/overwrite.rs:49,61-69`, `.constitution/tech-spec/guidelines.md:72,234,338-347`, `.constitution/reports/2026-10-07-reconciliation-2.yaml:5-6,14-15`, `tests/integration.rs:637-642,927-945`, `tests/skills_cli_compliance.rs:453-470`
- **Impact** — The repository guide describes two manual publishing mechanisms and calls the crate a library. The workflow can publish npm on a successful tag release or through manual dispatch. Its pipeline overview omits distribution and state. A contributor following only this map could overlook a publication or edit the wrong writer. The Stage 3 one-call rule contradicts its own man-page sentinel descriptions and the EPIC-K startup hook. Its output convention omits intentional stdout from validation, completions and `add --list`.
- **Effort and risk** — S · LOW, retain all owner-required checks. **Confidence** — HIGH.
- **Fix sketch** — Keep the owner gates and publication authorization prominent. Link to the corrected CI helper in G-01 and the publishing workflow. Document the existing startup and stream contracts. Name the compile, live-install and state boundaries. Add the missing overwrite-all key `o` to the guide and distinguish generated artifacts from source.
- **Decisive check** — Compare the actual clap tree, workflow triggers and owning modules with the guide. Regenerate the man page from the same revision when checking parity. The local page is ignored at `.gitignore:7`, and `.github/workflows/release.yml:46-58` generates the release copy.
- **Ownership and disposition** — SKP-H004/H005/H006, SKP-I007 and commits `e17914a` and `8357d1b`. A tag can publish npm. Cargo publication remains manual. Preserve the owner’s license header and pre-commit requirements. Reuse the EPIC-K Stage 3 reporter route for startup behavior.

<a id="a-02"></a>

### [A-02] Update preview and rejected first add can initialize state

- **Evidence** — `src/distribution/update.rs:166-168,235-238`, `src/state/installed.rs:275-297,446-452`, `site/content/docs/reference/cli.md:129,163-174`, `tests/distribution.rs:690-713`, `src/distribution/add.rs:110-136`, `src/distribution/install.rs:335-350,848-852`, `src/loader/project.rs:112-119`
- **Impact** — `update --diff` opens the writable store before its save guard. On first use that creates the configuration directory and empty YAML. On later runs Unix directory permissions are set again. This violates the preview contract even when no remote is selected. A first confirmed add also opens the writable store before rejecting an ambiguous plain leaf containing both entry filenames. No skill need be installed for the empty file to appear.
- **Effort and risk** — S · LOW, retain initialization on ordinary list. **Confidence** — HIGH.
- **Fix sketch** — Use a read-only snapshot for preview and install preflight. Treat an absent store as empty and preserve errors for existing invalid state. Initialize writable state only when entering an approved installation.
- **Decisive check** — Run both preview spellings and a rejected first add under separate absent configuration roots. Check absence before calling `list`. Repeat with known bytes and directory mode, and with malformed state.
- **Ownership and disposition** — SKP-I002 and SKP-I005 at `.constitution/tasks/completed/EPIC-I-distribution.yaml:177-181,339-342`. Retain intentional [store initialization](https://github.com/Tuvren/skillprism/blob/54000fa4f7c764042ea7dca4b6e223d11f67c3fc/.constitution/tasks/completed/EPIC-I-distribution.md#L100-L104) and ordinary `list` behavior.

<a id="a-28"></a>

### [A-28] Ordinary write errors can leave temporary siblings behind

- **Evidence** — `src/router/write.rs:25-44,159-170`, `src/state/installed.rs:283-297,335-340,364-411,755-767`, `.constitution/tech-spec/adrs/ADR-0005-atomic-writes.md:14-26`
- **Impact** — Once the sibling exists, an error writing or renaming it can return without cleanup. A failed state sync or permission change can do the same. Repeated retries can leave extra copies beside real output. The router test checks an obsolete name and the state test examines a successful save.
- **Effort and risk** — S · LOW, delete only the current attempt’s staging file. **Confidence** — HIGH.
- **Fix sketch** — Acquire an exclusively created staging file under a scoped cleanup guard. Remove that file on ordinary errors, disarm after rename and preserve the original diagnostic. Keep already completed writes intact.
- **Decisive check** — Make the final file destination an existing directory in a disposable fixture. [Unix rename semantics](https://doc.rust-lang.org/std/fs/fn.rename.html) require this replacement to fail. Check the old directory, unrelated siblings and error message. In a second disposable fixture, open the store first, then substitute a directory at the state destination before saving. Compare the sibling inventory and original error.
- **Ownership and disposition** — SKP-B004/I001. ADR-0005 and SKP-D003 allow interruption residue and defer startup cleanup. A returned error is a separate case from interruption, power loss and the source-workspace guard in E-02. See the HTML review at lines 784–789.

<a id="a-31"></a>

### [A-31] An empty home setting can change the selected local source

- **Evidence** — `src/distribution/source.rs:119-124,215-223,233-249,846-864`, `src/distribution/install.rs:433-436`, `src/distribution/detect.rs:59-69,78-90`, `src/router/paths.rs:274-303`, `src/state/installed.rs:417-432`, `site/content/docs/reference/cli.md:118-121`, `src/distribution/add.rs:69,80-86`
- **Impact** — The local source parser accepts a literal current-user tilde. When `HOME` is empty, replacing the tilde in `~/skills` with an empty string yields the absolute path `/skills`. A missing `HOME` leaves the spelling literal. Other components require a nonempty home for that purpose. Source listing reaches discovery without opening the state store, so a later store error cannot enforce consistent source selection.
- **Effort and risk** — S · LOW, preserve literal paths and existing platform defaults. **Confidence** — HIGH.
- **Fix sketch** — Use one checked current-user home lookup when the input actually needs expansion. Preserve explicit absolute paths, ordinary relative paths, literal other-user syntax and the distinct OpenCode configuration base. Keep detection optional.
- **Decisive check** — Use `add '~/skills' --list` with a literal tilde in a child process with a valid, empty and absent home. Require the intended discovery result or an actionable configuration error before discovery. Confirm that independent absolute sources still work.
- **Ownership and disposition** — SKP-I002 and the existing home-resolution precedent from SKP-D009. This is a concrete consequence of the repeated environment handling raised at HTML lines 758 and 995. The old build target itself remains retired.

<a id="a-29"></a>

### [A-29] Equivalent skill selectors disagree under `add --all`

- **Evidence** — `src/cli.rs:302-313`, `src/distribution/add.rs:117-126`, `src/distribution/install.rs:285-292,356-378,400-406`, `src/distribution/source.rs:172-191,252-270,704-717`, `site/content/docs/reference/cli.md:99-104,123`, `.constitution/tasks/completed/EPIC-I-distribution.yaml:107-109`
- **Impact** — Dispatch clears the explicit `--skill` argument under `--all`. The installer can restore a filter from the parsed source. In a repository with two skills, `owner/repo#main@pdf --all` selects only `pdf` while `owner/repo#main --skill pdf --all` selects both. The earlier acceptance case equates the two spellings.
- **Effort and risk** — S · MED, avoid silently broadening an existing selection. **Confidence** — HIGH.
- **Fix sketch** — Resolve both filters in one place. Preserve documented handling of `--skill` under `--all` and ask the owner to settle the source-embedded case before broadening it. Preserve explicit subpaths. Reject ambiguous combinations if needed to prevent surprise installs.
- **Decisive check** — Compare both spellings on one two-skill fixture with a recognized remote form served by a controlled local Git setup. Assert selected names, recorded rows and untouched destinations with and without `--all`. Keep the agent list constant.
- **Ownership and disposition** — SKP-I002 and the v0.4 selection changes in `c092b75`. The contract follow-through behind HTML lines 849–859 exposed this case. A-13 covers harness selection separately.

<a id="a-21"></a>

### [A-21] Scaffolding a valid numeric skill produces invalid input

- **Evidence** — `src/scaffold/skill.rs:24-30,60-76`, `src/validator/spec.rs:193-215`, `src/loader/project.rs:388-392,748-764`, `tests/integration.rs:483-493`, `tests/schemas.rs:237-279`, `src/cli.rs:945-952`
- **Impact** — `init skill 42` writes the unquoted value `name: 42`. The skill name format permits digits, yet the loader’s own regression fixture proves that exact YAML value fails as a number. The unquoted name `true` has the same problem. Several universally invalid names also reach disk before validation.
- **Effort and risk** — S · LOW, keep typed string values round-trippable. **Confidence** — HIGH.
- **Fix sketch** — Validate the universal name rules before creating files and serialize identifiers as YAML strings. Apply the same scalar discipline to generated harness ids and lists at `src/scaffold/harness.rs:38-48` and `src/scaffold/project.rs:28-34`.
- **Decisive check** — Run init, editor schema validation, CLI validate and build for `42`, `true` and a normal slug. Check string identity throughout. Invalid names should fail before any file appears.
- **Ownership and disposition** — CAP-014 and SKP-M003. This fixes the producer while leaving the proposed OD-02 loader policy intact.

<a id="a-19"></a>

### [A-19] Enumeration order changes manifests and override winners

- **Evidence** — `src/loader/project.rs:89-99,364-375`, `src/registry/mod.rs:58-85`, `src/resolver/mod.rs:91-96`, `src/cli.rs:633-647`, `src/router/manifest.rs:55-60,72-82`, `tests/examples.rs:243-266`
- **Impact** — Manifest groups are keyed in order but entries within a group retain filesystem order. Duplicate user definitions of one id silently take the last value read. [Rust’s directory API](https://doc.rust-lang.org/std/fs/fn.read_dir.html) gives no ordering guarantee. Two equivalent worktrees can produce different bytes or select a different definition.
- **Effort and risk** — S · LOW, preserve legitimate built-in replacement. **Confidence** — HIGH.
- **Fix sketch** — Sort discovered inputs by project-relative path and reject duplicate user ids with both origins. Keep a single user definition replacing a built-in. Order diagnostics by source and reference where practical.
- **Decisive check** — Feed opposite enumeration permutations and compare exact manifest bytes and diagnostics. Include `.yaml` and `.yml` files declaring the same id, plus a single allowed override. Reversed creation order alone may not reverse enumeration.
- **Ownership and disposition** — SKP-A003/A004, CAP-005/008. `tests/examples.rs:243-266` checks intended members. The reproducibility claim needs byte or order evidence.

<a id="a-17"></a>

### [A-17] A manifest without both path fields disappears before JSON validation

- **Evidence** — `schemas/harness-schema.json:72-98,134-145`, `src/registry/types.rs:44,97-99,127-133,149-157`, `src/router/paths.rs:64-70`, `src/cli.rs:537-539,637-648`, `src/router/manifest.rs:24-38`, `site/content/docs/reference/harness.md:145`
- **Impact** — A template with only one destination field is accepted. Path resolution returns no destination and drops even nonempty invalid JSON before the aggregate validator sees it. With a complete destination, syntactically valid scalars also pass despite the documented array of objects.
- **Effort and risk** — S · MED, existing partial definitions may need guidance. **Confidence** — HIGH.
- **Fix sketch** — Bind an enabled template to a complete destination during configuration validation. Keep absent manifests, capability declarations and deliberate empty renders distinct. Resolve whether custom entries must be objects before tightening that separate rule.
- **Decisive check** — Delete each path field in turn from the fixture in `tests/manifest_json.rs:63-80`. Require a field-specific error without output. Include an omitted definition, an intentionally empty render, a JSON scalar and a valid object.
- **Ownership and disposition** — SKP-L004/M001 and CAP-005. The schema and loader currently agree on the permissive shape. OD-02 concerns shape compatibility and does not resolve this semantic question.

<a id="a-25"></a>

### [A-25] Losing branch metadata turns a tracking install into a pin

- **Evidence** — `src/distribution/install.rs:226-254,1102-1105`, `src/distribution/network.rs:232-246`, `src/distribution/update.rs:272-286`, `site/content/docs/reference/cli.md:165`
- **Impact** — When cloning and local HEAD inspection succeed but the separate default-branch lookup fails, add stores the resolved commit as the requested ref. Update treats that fallback as an intentional immutable pin and skips it on every later invocation. If both metadata lookups fail the ref is absent, which also prevents update.
- **Effort and risk** — S · LOW, preserve explicit pins and avoid guessing old intent. **Confidence** — HIGH.
- **Fix sketch** — Keep requested tracking intent separate from observed revision. Read the successful checkout’s [symbolic HEAD](https://git-scm.com/docs/git-symbolic-ref) where available, otherwise keep a retryable unresolved state or fail with a concrete recovery action.
- **Decisive check** — Make only the post-clone branch lookup fail in a controlled Git fixture. Advance the default branch, retry update and compare bytes. Use a recognized remote form backed by a local fixture to prove an explicit commit pin stays fixed.
- **Ownership and disposition** — SKP-I002/I005. `b7de0a8` round 5 intended the fallback to preserve updatability. Existing ambiguous records need an explicit recovery policy.

<a id="e-01"></a>

### [E-01] Macro overrides can change the harness identity seen by a template

- **Evidence** — `src/engine/context.rs:115-124,137-168`, `src/validator/macros.rs:45-62`, `src/validator/variables.rs:95-99`, `site/content/docs/reference/templates.md:58-63,75-83`, `site/content/docs/how-to/vary-output-per-harness.md:38-44`, `schemas/harness-schema.json:100-104`, `schemas/skill-schema.json:122-125`
- **Impact** — Identity fields enter a string map before ordinary macros and skill overrides. A Claude override defining the macro `id` as `opencode` makes a condition select the wrong text while the destination remains Claude. A separate top-level variable named `harness` is accepted then hidden by the injected object.
- **Effort and risk** — S · MED, diagnose previously accepted conflicting macro names. **Confidence** — HIGH.
- **Fix sketch** — Reserve identity fields at one checked constructor for both macro inputs. Keep ordinary overrides intact. The reference explicitly exempts the `harness` variable, so obtain a compatibility decision for its warning or rejection.
- **Decisive check** — Feed each identity name through definition and skill macros, compare the rendered branch with the registry id and routed path, and preserve a valid `subagent_guide` override. Include an exact custom alias id.
- **Ownership and disposition** — SKP-B002/B003, ADR-0002 and the reserved-name precedent in `b7de20c`. The user-visible branch mismatch justifies enforcing the boundary.

<a id="h-02"></a>

### [H-02] Published compliance claims exceed the rendered-header checks

- **Evidence** — `README.md:5`, `site/layouts/home.html:107-115`, `site/content/docs/reference/templates.md:22-26,91-95`, `src/engine/frontmatter.rs:79-84,154-180`, `tests/rendered_frontmatter.rs:574-590`, `src/engine/helpers.rs:41-78`
- **Impact** — Public copy implies every compiled skill contains a valid name and description. Validation checks source metadata. The renderer checks a leading YAML mapping when present and the types of specified fields. Headerless content and a different rendered name are intentionally accepted. The filter also preserves an empty string while the reference conflates it with null.
- **Effort and risk** — S · LOW for documentation, preserve compatibility. **Confidence** — HIGH.
- **Fix sketch** — State exactly what validation, rendering and plain copying guarantee. Show how to emit portable frontmatter and distinguish an empty string from undefined or none. Keep full consumer compliance as a separate decision.
- **Decisive check** — Pair a headerless accepted template, a renamed string, the parse-only success followed by render failure at `tests/rendered_frontmatter.rs:64-96`, and empty-string/null examples with the published explanation.
- **Ownership and disposition** — SKP-L003 explicitly preserves these cases at `.constitution/tasks/completed/EPIC-L-yaml-safe-rendering.yaml:127-130`. Retain proposed OD-01 and deferred SKP-L005. The [Agent Skills specification](https://agentskills.io/specification) describes the finished file.

<a id="h-01"></a>

### [H-01] The main examples teach configuration the loader rejects

- **Evidence** — `examples/skills/quickstart/SKILL.md:23-25,38-40`, `examples/skills/quickstart/skill.yaml:8-16`, `src/loader/project.rs:443-452,521-530`, `schemas/skill-schema.json:112`, `site/content/docs/reference/skill-yaml.md:280`, `tests/examples.rs:305-336`, `src/registry/types.rs:92-93`, `CHANGELOG.md:58`, `src/engine/context.rs:25-27`, `src/types/project.rs:101-108,121`
- **Impact** — The rendered quickstart names the obsolete top-level `harnesses` paths even though the fixture correctly uses `overrides`. The schema prose and reference also describe a nested restriction the loader does not implement. Separately, the harness schema’s `~/.claude/skills` example gets joined literally under a home anchor.
- **Effort and risk** — S · LOW, preserve explicit migration examples. **Confidence** — HIGH.
- **Fix sketch** — Teach `overrides.<id>.variables` and `overrides.<id>.macros`. Distinguish a retired top-level key from a nested id. Show a relative user path and the OpenCode base exception. Align nearby explanatory comments without touching valid negative examples.
- **Decisive check** — Validate the documented paths against the shipped YAML and render the tutorial. Use the custom harness example in an isolated home and compare the resolved path with its documented location.
- **Ownership and disposition** — Current examples and schema maintainers, under the terminology decision in [issue 24](https://github.com/Tuvren/skillprism/issues/24). Compare `schemas/harness-schema.json:81-84` with `src/router/paths.rs:44-48,281-294`. SKP-K003 and SKP-M004 addressed narrower documentation surfaces.

<a id="g-07"></a>

### [G-07] Verbose output describes different inputs from the renderer

- **Evidence** — `src/cli.rs:281,514-516,846-855,1023-1035`, `src/engine/context.rs:115-117`, `src/types/project.rs:110-117`, `examples/skills/quickstart/skill.yaml:8-16`, `tests/examples.rs:305-329`
- **Impact** — The log labels each harness but prints the base map. OpenCode’s example greeting differs in the file, and an override-only variable can yield a misleading empty-map message. The validate summary counts pairs as skills and its dispatch ignores global verbosity.
- **Effort and risk** — S · LOW, preserve output channels and avoid extra disclosure. **Confidence** — HIGH.
- **Fix sketch** — Use the same effective variable view for diagnostics and rendering. Prefer names and provenance when values may be private. Name pair and skill counts accurately and either implement the declared validate timings or narrow the promise.
- **Decisive check** — Use the existing quickstart plus an override-only variable. Compare per-harness diagnostics against output using harmless fixture values. Validate one skill for two harnesses and check that counts and streams are unambiguous.
- **Ownership and disposition** — SKP-D004/D005 originally cover build timing and parent/child values. The later per-harness overrides change what users need from `site/content/docs/reference/cli.md:41`. The validate timing expectation comes from `.constitution/architecture/resilience.md:33`.

<a id="h-05"></a>

### [H-05] A capability mismatch skips a build pair but aborts an install

- **Evidence** — `site/content/docs/reference/skill-yaml.md:89`, `site/content/docs/explanation/capabilities.md:8-12`, `src/resolver/mod.rs:91-99`, `src/distribution/install.rs:308-349,751-758,1149-1163`, `src/distribution/update.rs:217-239,489-500`, `examples/README.md:137-156`
- **Impact** — Build and validate collect incompatible pairs as skips. Add and update propagate the same missing capability as a failure before that skill writes. The loop stops and earlier saved skills remain. An author following the general skip rule can see an apparently valid mixed-harness project fail to install.
- **Effort and risk** — S · LOW for clarification, obtain a ruling before changing behavior. **Confidence** — HIGH.
- **Fix sketch** — Document eligibility per command and have the product owner decide whether an explicit install request must succeed for every selected harness. Keep unknown ids fatal and avoid silently changing the existing fail-closed install gate.
- **Decisive check** — Use `mcp-builder` with Claude and OpenCode for build and add. For update, first install an eligible version for both, then require `allowed-tools` in the next revision. Check status, stderr, installed files and state. Test an unknown id separately.
- **Ownership and disposition** — SKP-B001/I002/I005, `7bf287d` and `.constitution/architecture/boundaries.yaml:36-46,91-102`. The build skip is a delivered decision. The remaining question concerns distribution.

<a id="d-03"></a>

### [D-03] Several tests pass when the behavior under test is absent

- **Evidence** — `src/cli.rs:441-448,463-472,1181-1197`, `src/types/project.rs:21-31`, `src/router/mod.rs:1499-1527`, `src/router/write.rs:30-42,160-169`, `tests/integration.rs:107-158,948-993,1019-1055`
- **Impact** — The unknown-harness unit fixture uses rejected project keys and accepts any error before selection. The sidecar collision case already collides on its primary paths. The writer test checks an obsolete temporary name. The second preview check asserts file existence without comparing content. The documentation check skips an entire line containing `yaml_str`. A second unfiltered string on that line therefore escapes the assertion.
- **Effort and risk** — S · LOW, preserve the stronger public checks. **Confidence** — HIGH.
- **Fix sketch** — Retire the redundant harness case in favor of the existing public diagnostic assertion. Use two sidecars with the same filename on a single pair, check the exact disputed path, enumerate actual staging siblings and compare byte inventories on a changed preview. Check each documented interpolation separately.
- **Decisive check** — Check the tests against deliberate omissions in an isolated future review. Removing sidecar registration, leaking a real staging file or writing during preview must each fail its own assertion. Include two interpolations on one line with only one filtered. Keep the valid unknown-harness integration test.
- **Ownership and disposition** — SKP-F001, SKP-D006, SKP-L002, CAP-015 and ADR-0005. The stale temporary naming description is already superseded in code. The issue is the insensitive assertion.

<a id="g-08"></a>

### [G-08] Unexplained and obsolete lint exceptions are easy to copy

- **Evidence** — `src/distribution/update.rs:342,447,542-553,712,803,1008`, `src/distribution/install.rs:274`, `src/types/project.rs:52-53`, `src/validator/spec.rs:99-107`, `.constitution/tech-spec/guidelines.md:315-318`, `.constitution/tasks/completed/EPIC-G-code-quality.yaml:93-113`
- **Impact** — Seventeen of 31 allowance attributes lack the prescribed reason marker. The `too_many_arguments` allowance at `src/distribution/update.rs:542` decorates `SharedOutputs`, a struct. `directory_name` carries a dead-code allowance even though validation reads it. A contributor can copy exceptions that hide future mistakes and no longer explain a necessary trade-off.
- **Effort and risk** — S · LOW for targeted cleanup, keep intentional exceptions. **Confidence** — HIGH.
- **Fix sketch** — Remove obsolete exceptions first. Bind necessary allowances to the affected item or configuration. Reconcile comment-based reasons with compiler metadata in Stage 3 before adopting a reason lint. Use expectations only where the lint is expected to fire in the relevant build.
- **Decisive check** — Check normal and test targets under Rust 1.85. A newly unexplained suppression should fail with a remedy, an intentionally justified case should pass, and an expired expectation should be detected. Preserve the explicit independent-capabilities exception.
- **Ownership and disposition** — SKP-G004/G005/G008 and the owner’s zero-warning policy. HTML lines 928–931 and 1017–1035 identify the guard opportunity. The suggested settings need the compatibility changes recorded in the cross-check.

<a id="e-02"></a>

### [E-02] Temporary source workspaces survive ordinary error returns

- **Evidence** — `src/distribution/install.rs:971-1015`, `src/distribution/network.rs:73-90,114-118,604-627`, `src/distribution/update.rs:62-67`
- **Impact** — The staging guard is constructed after configuration writes, copying and project loading. An invalid leaf that passes format detection but fails schema loading returns before the guard exists. The optional clone path also creates a directory before a fallible command and only cleans up selected outcomes.
- **Effort and risk** — S · LOW, transfer cleanup responsibility exactly once. **Confidence** — HIGH.
- **Fix sketch** — Acquire the cleanup guard immediately on directory creation, as on the primary clone path. Transfer it explicitly on success. A source-aware loader may eventually eliminate synthetic projects.
- **Decisive check** — Compare an isolated scratch directory before and after a leaf with a valid format marker and unknown field, a copy failure, a successful client probe followed by a failed clone launch and a successful install. Ensure unrelated directories are untouched.
- **Ownership and disposition** — ADR-0008:51 and the guard intent in `b7de0a8`. `2164107` changed prompt aborts to errors. These are ordinary failure returns, independent of crash recovery.

<a id="g-01"></a>

### [G-01] The local CI helper can fail on first setup

- **Evidence** — `scripts/ci-check.sh:18-40`, `rust-toolchain.toml:1-4`, `.github/workflows/ci.yml:20-36`
- **Impact** — The helper prefix-matches installed toolchains and assumes the components exist. On a miss it passes `--component clippy rustfmt`. The [rustup 1.29.4 parser](https://github.com/rust-lang/rustup/blob/1.29.4/src/cli/rustup_mode.rs#L434-L451) uses a comma-delimited component argument and accepts multiple positional toolchains. The bare `rustfmt` token is outside the component argument.
- **Effort and risk** — S · LOW, leave the existing Cargo gates intact. **Confidence** — HIGH.
- **Fix sketch** — Use `--component clippy,rustfmt` or repeat the flag. Check the exact requested toolchain and both components. Prefer one source for the Rust version. Preserve the existing no-rustup guidance and restore a link to the corrected helper.
- **Decisive check** — Exercise a clean setup, a minimal profile missing one component and a machine with another patch installed. Compare the effective Rust version and four Cargo checks with CI.
- **Ownership and disposition** — SKP-A001/F002. `ac1ef7b` already aligned devenv’s Rust selection. This problem is in the independent shell helper. The helper was introduced in `b7de0a8`. The link in the earlier README disappeared in `eb6d8b3`.

<a id="f-04"></a>

### [F-04] The same Hugo version can select different build bytes

- **Evidence** — `devenv.nix:7-18`, `.github/workflows/deploy-site.yml:20-44`, `.constitution/tech-spec/stack.yaml:2-12`
- **Impact** — Local Nix pins the Linux Hugo archive by digest. Pages fetches the same version by URL and immediately extracts it. [An earlier same-version rebuild](https://github.com/Tuvren/skillprism/commit/7ca1448b55e3d68e1987cdf393ca71842cc60b1f) already required a digest change. After a replacement, cached Nix users could keep the older bytes while Pages accepts the new ones. A fresh Nix fetch would reject the changed digest.
- **Effort and risk** — S · LOW, retain the current verified artifact and version. **Confidence** — HIGH.
- **Fix sketch** — Share one reviewed version and artifact identity per supported host. Verify the expected digest before extraction in the site build used by both contribution checks and deployment. Keep the developer-platform decision in G-02 separate.
- **Decisive check** — Compare the pinned value with the exact archive bytes and fail an offline fixture whose bytes differ. On 2026-12-28 the Nix value, streamed Linux archive and [published Hugo checksums](https://github.com/gohugoio/hugo/releases/download/v0.163.3/hugo_0.163.3_checksums.txt) agreed. No mismatch is alleged for this release.
- **Ownership and disposition** — SKP-A001/M002 and the settled Hugo inventory entry. HTML lines 964–967 identified the workflow difference. The repository’s prior rebuild supplies the reason to act.

<a id="f-03"></a>

### [F-03] The launcher’s runtime prerequisites are easy to miss

- **Evidence** — `README.md:11-24`, `npm/README.md:24-32`, `npm/package.json:20-22`, `npm/bin/cli.mjs:1,197-206`, `site/content/docs/how-to/install-skillprism.md:10-34`
- **Impact** — The main instructions offer Bun installation without the Node shebang or xz-capable tar prerequisites. [Bun normally respects a Node shebang](https://bun.com/docs/runtime). The declared floor includes Node 18 and 20, both [end of life](https://nodejs.org/en/about/previous-releases). A Node 24 publishing job establishes no runtime coverage for those users.
- **Effort and risk** — S · LOW, document the current floor and leave a support change to the owner. **Confidence** — HIGH.
- **Fix sketch** — Explain that installation provides a launcher, the first invocation downloads the binary, and a supported Node LTS is recommended. Distinguish the package manager, launcher runtime, native binary and Git requirement. Decide whether to prove or change the advertised floor separately.
- **Decisive check** — Verify the published entrypoint with the declared minimum and a supported LTS in a controlled fixture. Exercise missing tar and missing Node guidance. Confirm direct native invocation stays independent of the launcher.
- **Ownership and disposition** — SKP-I009, NFC-02 and the Node inventory record. Preserve the declared floor until an owner makes a support decision.

<a id="g-04"></a>

### [G-04] The current validator cannot examine the legacy product layout

- **Evidence** — `.constitution/constitution.yaml:1-8`, `.constitution/prd/changelog.yaml:2-12`, `.constitution/tasks/completed/EPIC-I-distribution.yaml:111-113,511-519`, `.constitution/tasks/critical-path.md:1-9`
- **Impact** — Tooling 0.5.0 returns STR-008 before loading records. The 2026 migration kept an index-install acceptance example and lost the explicit deferral recorded in the [pre-migration Epic I](https://github.com/Tuvren/skillprism/blob/54000fa4f7c764042ea7dca4b6e223d11f67c3fc/.constitution/tasks/completed/EPIC-I-distribution.md#L35-L38). A new pathname alone cannot recover that decision.
- **Effort and risk** — M · MED, preserve historical meaning through migration. **Confidence** — HIGH.
- **Fix sketch** — Use the framework’s separate layout upgrade process. Preserve recovery references, reconcile current stage prose and route historical omissions without rewriting archives. Keep product decisions separate from schema changes.
- **Decisive check** — Compare the pre-migration records with the current owners and proposed migration. After an authorized upgrade, require complete validation, an explicit review of remaining obligations and a reconciled derived view. Verify that index installation remains deferred.
- **Ownership and disposition** — Framework maintenance, migration `11b5a4a` and the product revision already recorded at `.constitution/prd/changelog.yaml:12`. No migration, rendering or specification edits belong to this audit.

<a id="a-11"></a>

### [A-11] A repository-root skill changes identity across commands

- **Evidence** — `src/distribution/install.rs:292-344,356-369,426-475,615-631,1001-1005`, `src/distribution/network.rs:267-281`, `src/distribution/update.rs:370-382`, `src/validator/spec.rs:99-107`, `tests/distribution.rs:444-498`, `src/distribution/source.rs:119-124,233-249`
- **Impact** — A remote plain root receives the repository slug only after filtering. Listing and selection use the temporary checkout basename. Update compares the stored slug to another temporary basename. A manifested root with a declared name is staged under the temporary basename and can fail the directory-name rule.
- **Effort and risk** — M · MED, retain existing slug and explicit subpath behavior. **Confidence** — HIGH.
- **Fix sketch** — Resolve a stable source-relative identity before list, filtering, staging, add and update. Preserve the repository slug for an unqualified plain root and define the manifested root’s logical directory from its declared name. Reject ambiguous duplicates.
- **Decisive check** — Extend the existing root Git fixture through list, selection by the listed name, add, an upstream commit, update and removal for both formats. Assert that no temporary directory name appears as the skill identity. Also list `.` from a local skill root and require a meaningful basename.
- **Ownership and disposition** — SKP-I002/I005. `b7de0a8` round 19 specifically chose a stable repository-root name. The current integration case proves only the unfiltered plain add.

<a id="a-10"></a>

### [A-10] Installation loses source group variables

- **Evidence** — `src/loader/project.rs:68-98,167-174,215-219,377-385`, `src/validator/variables.rs:37-53`, `src/distribution/install.rs:744-746,979-1014`, `src/distribution/update.rs:463-465`, `site/content/docs/reference/skill-yaml.md:16`
- **Impact** — Build carries ancestor variables into a leaf. Add and update stage only that leaf in a synthetic project. A project that builds with a parent-only value can fail installation as undefined, even when installing from the full source root.
- **Effort and risk** — M · MED, separate source context from the destination registry. **Confidence** — HIGH.
- **Fix sketch** — Retain the group ancestry of a discovered project skill and load it through the same variable merge as build. Keep standalone leaf behavior explicit and continue using the destination’s chosen harnesses.
- **Decisive check** — Give the leaf at `src/loader/project.rs:1130-1159` a valid description and interpolate the inherited `theme`. Compare build and add. For update, start with an installable revision, then move the interpolated value into the parent. Check child and harness precedence as well.
- **Ownership and disposition** — CAP-003, BND-02/BND-09 and SKP-I002/I005. Scope the proof to a supplied source project. There is no need to search outside a standalone input.

<a id="a-23"></a>

### [A-23] Equivalent template lookups receive different validation

- **Evidence** — `src/validator/variables.rs:28-49,58-75`, `src/validator/macros.rs:33-62`, `src/engine/context.rs:115-124`, `.constitution/tasks/completed/EPIC-B-pipeline.yaml:71-82`
- **Impact** — With a map under `team`, the validator compares `team.lead` as one string to top-level keys and rejects a valid lookup. Conversely `harness['missing']` can escape the dotted macro check. The allowlist also exempts `g` without a matching injected value. The locked [metadata walker](https://docs.rs/crate/minijinja/2.21.0/source/src/compiler/meta.rs) distinguishes attribute and subscript expressions.
- **Effort and risk** — M · MED, dynamic expressions need separate treatment. **Confidence** — HIGH.
- **Fix sketch** — Resolve statically known paths against the effective context, including literal subscripts, and keep the existing environment lookup for globals. Prune unsupported static exemptions such as `g` against the [locked global set](https://docs.rs/crate/minijinja/2.21.0/source/src/defaults.rs). Specify the runtime fallback for genuinely dynamic lookups without imposing a user variable schema.
- **Decisive check** — Compare dotted and bracket access for present and absent keys, valid loop locals, both branches, real globals, `skill_ref` and a missing literal macro. Assert matching public results for main, nested and inline templates.
- **Ownership and disposition** — SKP-B003 explicitly calls for nested lookup. CAP-006 and the fixes in `913fa1b` and `b7de20c` require retaining valid helpers and globals. Variable type enforcement remains deferred.

<a id="a-18"></a>

### [A-18] Project discovery can silently omit deeply nested skills

- **Evidence** — `src/loader/project.rs:54-101,124-130,364-375`, `site/content/docs/reference/skill-yaml.md:16`, `.constitution/architecture/risks.md:5`, `AGENTS.md:98`
- **Impact** — An unmarked `skills/team/` containing only `domain/demo/SKILL.md` below it fails the one-level lookahead. Even a `domain/skill.yaml` cannot help if the walker never enters `team`. Adding an unrelated direct skill changes whether `demo` exists to the compiler. Only the lookahead turns enumeration errors into false. The normal walker propagates them.
- **Effort and risk** — M · MED, keep existing leaf and group semantics. **Confidence** — HIGH.
- **Fix sketch** — Traverse the supported directory tree once in a stable order, stop at skill roots and propagate enumeration errors. Make any intentionally excluded directory class explicit. Keep the existing child-wins rule on visited groups.
- **Decisive check** — Build and validate trees with and without the unrelated sibling, including a named group below an unmarked folder. Check the same nested skill is found exactly once and an unreadable subtree produces a diagnostic.
- **Ownership and disposition** — SKP-A003, BND-02 and the recursive discovery commitment in `AGENTS.md`. The one-level inheritance note is a separate specification issue. Code propagates accumulated variables through multiple visited groups.

<a id="d-01"></a>

### [D-01] The custom harness lifecycle test skips the update it claims to check

- **Evidence** — `tests/distribution.rs:74-79,717-759,785-789,808-851`, `src/distribution/update.rs:272-276,400-405,463-477`, `src/distribution/install.rs:1090-1097`, `src/distribution/remove.rs:334-346,636-642`
- **Impact** — The test installs a local source and checks existence after update, which immediately skips local skills. A user-scoped custom install records no project root. From a neutral directory, removal and an actual remote update can no longer resolve the original custom id. A different project may supply a different definition.
- **Effort and risk** — M · MED, user-scope registry provenance needs a policy. **Confidence** — HIGH.
- **Fix sketch** — Separate the identity of a user install from the provenance needed to reproduce its harness. Require an explicit context or retain sufficient installation metadata. If context is unavailable, report the exact recovery path before changing files.
- **Decisive check** — Use two commits in a local Git repository. Prove changed bytes, configuration and state from the original project, then try a neutral directory and a second project defining the same id. Require safe, explicit outcomes for update and remove.
- **Ownership and disposition** — SKP-I006, commit `325fcf4` and [issue 22](https://github.com/Tuvren/skillprism/issues/22). Preserve local-source skipping and the user key in `.constitution/tech-spec/data-models/installed.md:7`.

<a id="d-02"></a>

### [D-02] Manifest tests prove JSON generation but leave discovery unproven

- **Evidence** — `src/builtin_harnesses/claude.yaml:13-26`, `src/builtin_harnesses/codex.yaml:13-26`, `src/router/manifest.rs:63-84`, `tests/manifest_json.rs:23-26,83-98`, `tests/examples.rs:243-274`, `.constitution/prd/capabilities.yaml:38-46`
- **Impact** — Both built-ins emit skill arrays. The [Claude plugin reference](https://code.claude.com/docs/en/plugins/manifest-reference) describes an optional plugin object under `.claude-plugin/plugin.json`. The [Codex repository marketplace reference](https://developers.openai.com/plugins/build/plugins) places a named object with a plugins collection under `.agents/plugins/marketplace.json`. The current `dist` arrays differ in location and structure. This comparison says nothing adverse about direct skill installation.
- **Effort and risk** — M · MED, changing public artifact formats affects consumers. **Confidence** — HIGH.
- **Fix sketch** — Decide whether these are skillprism inventory files or actual consumer artifacts. For inventories, narrow the guarantee and preserve the current format. For consumer artifacts, name the target contract and version before changing output.
- **Decisive check** — Check a built directory against fixtures for the chosen consumer contract, including file layout and references. Require a consumer acceptance result before asserting discovery. A JSON parse alone cannot confer that guarantee.
- **Ownership and disposition** — CAP-005, SKP-B003/L004 and `flow-generate-manifest`. Keep the compile-only split and the marketplace expansion limits in `.constitution/prd/out-of-scope/plugin-marketplace.md`. This calls for a product decision, with no storefront work implied.

<a id="a-16"></a>

### [A-16] A skipped skill can acquire new manifest metadata

- **Evidence** — `src/cli.rs:535-541,566-579,593-600,732-756`, `src/router/mod.rs:374-405,452-474`, `src/router/overwrite.rs:35-55,83-115`, `.constitution/tasks/completed/EPIC-D-safety.yaml:45-51`
- **Impact** — Manifest candidates are collected before overwrite responses. Decline the changed primary but allow its aggregate, or let the aggregate be new. A new path can still be written after skip-all. The old file remains while the index can describe the rejected version. The prompt offers a path without the promised change summary.
- **Effort and risk** — M · MED, a shared manifest spans several decisions. **Confidence** — HIGH.
- **Fix sketch** — Compute a coherent result for each aggregate. Withhold and explain it when a skipped dependency prevents a truthful replacement, or preserve the verified previous entry. Show a short summary using the preview data before consent.
- **Decisive check** — With two skills, change one description and decline that primary in a terminal. Exercise an existing and an absent manifest, plus skip-all. Compare the retained skill, manifest and summary. Assert that no declined metadata appears as applied.
- **Ownership and disposition** — CAP-005, SKP-D002 and SKP-L004. Retain validation of all prospective JSON before the first write, and allow explicitly accepted independent files to stand.

<a id="a-20"></a>

### [A-20] Nested asset discovery disagrees with copying and state

- **Evidence** — `src/loader/project.rs:260-289,313-326`, `src/router/write.rs:81-103,137-149`, `src/distribution/install.rs:574-590,1132-1146,1214-1228`, `src/distribution/update.rs:891-893,930-940,1044-1058`, `site/content/docs/reference/directories.md:14-16`
- **Impact** — Template discovery skips nested dot-directories. Copying filters hidden names only at the root and checks the `.j2` extension before testing whether an entry is a directory. A nested `.cache` may ship ordinary files, while `references/format.j2/guide.md` can be missing even though the suffix rule is for files. In a typed update, enumeration can include this guide and record its new hash even when copying skipped its parent directory.
- **Effort and risk** — M · MED, avoid changing plain-format copy semantics accidentally. **Confidence** — HIGH.
- **Fix sketch** — Give the inventory walker one file-kind policy for hidden directories, ordinary assets and actual template files. Share the policy with collision detection, preview, copy and update. Preserve the format distinction for plain input.
- **Decisive check** — Compare build, add and update for nested hidden directories and an ordinary file under a directory ending in `.j2`. Assert the complete intended path list and bytes, including a real template in that subtree.
- **Ownership and disposition** — CAP-002, `27a7a24` and [issue 46](https://github.com/Tuvren/skillprism/issues/46). The narrower question is how to classify directories consistently.

<a id="g-06"></a>

### [G-06] Runtime diagnostics lose the failing template and the repair hint

- **Evidence** — `src/engine/mod.rs:80-88,175-200,227-237`, `src/distribution/install.rs:64-83,490-491,1037-1054`, `src/validator/mod.rs:35-65`, `src/cli.rs:1006-1019`, `src/engine/mod.rs:643-654`, `src/distribution/update.rs:89-92,604-610`, `src/router/mod.rs:176-181,240-248`
- **Impact** — A runtime-only failure inside a nested template can display a line without the stored template path. Distribution flattens validation errors to their short display text and replaces render help. Collision handling prints raw debug output and labels discovery or path failures as collisions.
- **Effort and risk** — M · LOW, preserve the existing structured errors. **Confidence** — HIGH.
- **Fix sketch** — Keep the repository-relative origin through staging, surface the template path and render diagnostics through the configured miette handler. Preserve error causes and suggested repairs. Distinguish path resolution, discovery and actual collisions.
- **Decisive check** — Cause a runtime `yaml_str` collection error in a nested file, a syntax error during add and a malformed rendered header in update. Assert original file, useful location when available, precise issue, actionable help and clean data stdout.
- **Ownership and disposition** — NFC-03, SKP-D007, ADR-0007 and `.constitution/tasks/completed/EPIC-L-yaml-safe-rendering.yaml:284`. Extend the existing diagnostic route in `.constitution/reports/2026-10-07-reconciliation-2.yaml:5-21`.

<a id="d-04"></a>

### [D-04] Parallel tests share the process environment and working directory

- **Evidence** — `src/router/paths.rs:310-355,539-570`, `src/distribution/source.rs:233-249,846-853`, `src/cli.rs:1181-1197`, `tests/distribution.rs:74-80,500-521`, `src/state/installed.rs:515-516,729-751`
- **Impact** — In the unit-test process, one group changes HOME and XDG under a voluntary lock. A source test reads HOME twice without the lock and does nothing if the first read fails. Another test changes process cwd. Separately, integration Git fixtures inherit host defaults and check process startup while accepting nonzero completion. These are uncontrolled inputs under [Rust’s parallel test default](https://doc.rust-lang.org/book/ch11-02-running-tests.html#running-tests-in-parallel-or-consecutively). No tests were run locally, so flake frequency is unknown.
- **Effort and risk** — M · LOW, isolate only the cases that need system inputs. **Confidence** — HIGH.
- **Fix sketch** — Follow [Rust’s environment guidance](https://doc.rust-lang.org/std/env/fn.set_var.html) and use child-process environment and working-directory overrides or pass explicit roots. Isolate the Git configuration and assert successful setup with useful captured errors. Avoid global serialization of the suite. If a shared test guard remains, put it in test support. The store’s current dependency on router test utilities is confined to tests.
- **Decisive check** — Run the affected behaviors together in the default parallel mode and compare with isolated execution. Start once with HOME unset in the child and once with Git defaults that differ from the fixture. Require real assertions on every path.
- **Ownership and disposition** — SKP-F001/I006 and the isolation work in `86ba830`. Reuse the existing subprocess pattern. D-03 removes the obsolete cwd mutation.

<a id="d-09"></a>

### [D-09] Interruption and interactive decisions lack decisive end-to-end evidence

- **Evidence** — `.constitution/tasks/completed/EPIC-D-safety.yaml:45-51,69-81`, `src/cli.rs:435-441,968-1004`, `src/router/overwrite.rs:35-69,83-115`, `src/router/write.rs:25-42`, `tests/distribution.rs:889-947`, `site/content/docs/reference/cli.md:19-22,32`
- **Impact** — The prompt’s unit-test configuration returns the non-terminal branch. Public tests cover noninteractive refusal and shared output. SKP-D002’s promised change summary is visibly missing from the real prompt, as described in A-16. The advertised signal exits, terminal decisions and on-disk bytes during interrupted copies are separate promises. Source wiring alone cannot prove them.
- **Effort and risk** — M · LOW, avoid timing-dependent tests. **Confidence** — HIGH.
- **Fix sketch** — Use a child process with a controlled terminal and a deterministic readiness condition. A small input reader can isolate response parsing, but preserve the actual terminal path in the public check. Record exit, stdout, stderr, directory contents and store transitions. Avoid fixed sleep intervals and keep credentialed release operations out of this check.
- **Decisive check** — Through a terminal, check the change summary before yes, no, overwrite-all, skip-all and abort. During `build`, check exit 130 on SIGINT and 143 on Unix SIGTERM. Separately, synchronize an interruption during replacement and check that completed files remain intact and no final file is partial. Permit documented staging residue.
- **Ownership and disposition** — SKP-D002/D003, ADR-0005, SKP-I008 and `.constitution/architecture/resilience.md:16-19`. Reuse one CLI driver across the consent findings. Historical manual prompt checks do not establish the newer transition matrix.

<a id="d-05"></a>

### [D-05] The launcher’s public contract lacks a contribution check

- **Evidence** — `npm/bin/cli.mjs:52-92,99-125,131-150,197-206,221-248`, `npm/README.md:56-70`, `.github/workflows/ci.yml:11-36`, `.github/workflows/release.yml:113-163`, `.constitution/tasks/completed/EPIC-I-distribution.yaml:463-478`
- **Impact** — SKP-I009 names download, argument forwarding and reuse. Its Rust verification does not drive the JavaScript entrypoint. A real example is child startup failure. The tar process listens for errors, but the executable child only listens for exit. An asynchronous [spawn failure](https://nodejs.org/api/child_process.html#event-error) escapes the outer promise handler.
- **Effort and risk** — M · LOW, use offline fixtures and keep publishing separate. **Confidence** — HIGH.
- **Fix sketch** — Give the public launcher a controlled local metadata and archive fixture, isolated home and deterministic child. Handle child startup failure once with an actionable message. Add the behavior check to contribution CI independently of release credentials.
- **Decisive check** — Check cold and warm use, pinned offline reuse, latest-version selection, startup errors, exit status, signals, arguments and simultaneous launches. Distinguish an embedded checksum, a successful release lookup, unavailable checksums with a warning, and a mismatch that stops before child execution. Assert output channels independently.
- **Ownership and disposition** — SKP-I009, SKP-F002 and `.constitution/tech-spec/guidelines.md:304`. Retain the decision against a network-dependent live recipe. An unpinned run intentionally checks the latest version before cache lookup. The warning policy comes from `79a1c59`. A stricter policy needs an explicit decision.

<a id="d-10"></a>

### [D-10] Pull requests can pass without building the documentation site

- **Evidence** — `.github/workflows/ci.yml:3-36`, `.github/workflows/deploy-site.yml:3-7,19-49`, `tests/integration.rs:107-158,264-295`, `tests/manifest_json.rs:220-235`, `tests/schemas.rs:122-174`, `site/hugo.toml:8-24`
- **Impact** — Contribution tests inspect Markdown, manifest examples and Hugo mount declarations. They do not compile the Hugo layouts or compare the generated schema files. A broken layout can first be detected after merge. The successful site deployment for this revision is useful evidence for these inputs alone.
- **Effort and risk** — M · LOW, keep deployment permissions out of contribution checks. **Confidence** — HIGH.
- **Fix sketch** — Provide a non-deploying build for changes that can affect site output. Use the same pinned Hugo artifact and base path, compare the three generated schemas byte for byte, and check a representative rendered page. Keep the deployment trigger and credentials separate.
- **Decisive check** — Exercise a valid site, a broken layout and a missing generated schema. Also require `index.html` and `favicon.svg` alongside the schema checks. Confirm that no publishing, environment approval or live server is required. Keep the existing fast Rust assertions for authoring feedback.
- **Ownership and disposition** — SKP-F002/I007/M002 and `.constitution/tasks/completed/EPIC-M-published-json-schemas.yaml:84-94`. HTML lines 914 and 964–967 raise a real build gap. The existing Stage 3 choice against an interactive server recipe still holds.

<a id="a-27"></a>

### [A-27] Simultaneous first launches share temporary files

- **Evidence** — `npm/bin/cli.mjs:146-152,159-194,221-234`, `.constitution/tasks/completed/EPIC-I-distribution.yaml:466-478`
- **Impact** — Two launches can both see a cache miss and share one download and extraction directory. Once both extracts finish, the first rename can remove the second caller’s source. Either caller’s cleanup can remove the other’s work. This is a possible interleaving, with no claim about its frequency.
- **Effort and risk** — M · LOW, retain the final version and target cache key. **Confidence** — HIGH.
- **Fix sketch** — Allocate a private staging directory inside the cache per attempt. Prepare permissions before publication, handle a completed peer and clean only the current attempt’s files.
- **Decisive check** — Synchronize two cold invocations against a controlled local archive. Require two successful `--help` results, one usable final entry, no residual staging files and a successful warm call.
- **Ownership and disposition** — SKP-I009 and D-05. The v1 single-writer choice applies to the Rust install store. It defines no launcher concurrency contract.

<a id="d-06"></a>

### [D-06] Release versions and host coverage rely on manual cross-checks

- **Evidence** — `.github/workflows/release.yml:13-36,43-59,80-109,113-163`, `Cargo.toml:3`, `npm/package.json:3`, `site/hugo.toml:59`, `.constitution/prd/constraints.yaml:2-11`, `AGENTS.md:57`
- **Impact** — The tag, crate, npm package and site supply separate versions. The checksum loop accepts whichever archives are present. Packaging tolerates a failed `NOTICE` or man-page copy at `.github/workflows/release.yml:58`. A release can therefore succeed with incomplete contents. Intel macOS is targeted on `macos-15`, an [Arm runner](https://docs.github.com/en/actions/reference/runners/github-hosted-runners). Running the man-page sentinel there shows useful execution, but does not establish the stated native `--version` meter on all three hosts.
- **Effort and risk** — M · LOW, preserve the existing tag and manual paths. **Confidence** — HIGH.
- **Fix sketch** — Use a read-only release-input check for the version tuple, required files, three target names and matching manifest entries. Require the two promised copies to succeed. Retain native version evidence on the promised hosts. Keep the publishing job narrowly responsible for publishing.
- **Decisive check** — Exercise a correct tuple, a mismatch, an absent archive and each missing required member. Capture the actual target, compiler and `--version` output for each host. For a manual npm-only run compare with the existing release selected by the package.
- **Ownership and disposition** — SKP-H006, NFC-01 and `e17914a`. Current v0.6.0 artifacts agree. A branch dispatch can publish an existing npm version without rebuilding the GitHub release. A dispatch on a `v*` tag can also run the release jobs.

<a id="c-01"></a>

### [C-01] One upstream repository still costs one remote probe per skill

- **Evidence** — `src/distribution/update.rs:39-59,216-238,288-294,321-332,370-377`, `src/distribution/network.rs:198-225`
- **Impact** — Checkout caching saves clones. If N eligible records with a stored revision share one source and ref and all are reached, the current path still makes N explicit `ls-remote` probes. A changed source additionally repeats local HEAD resolution and whole-source discovery per selected skill. This adds network round trips and can mix observations within a run.
- **Effort and risk** — M · LOW, bound the cache to a single command. **Confidence** — HIGH.
- **Fix sketch** — Cache one successful, exact ref observation per source and ref, then index a checkout by source-relative root. Keep per-skill application and save boundaries. Do not persist a freshness cache across invocations.
- **Decisive check** — Count Git operations and tree walks for one and many skills from one fixture at unchanged and changed revisions. Expect one observation per distinct ref, one checkout when needed and one discovery per source root, with equivalent files and records.
- **Ownership and disposition** — SKP-I005, ADR-0004 and `.constitution/prd/constraints.yaml:82-84`. The repeated operations are proven. Their wall-clock cost is unmeasured. Address ref correctness in A-24 before caching.

<a id="c-02"></a>

### [C-02] Preflight retains asset bytes per harness and renders again

- **Evidence** — `src/distribution/install.rs:482-544,767-789`, `src/distribution/update.rs:604-614`, `src/engine/mod.rs:108-145`, `src/cli.rs:535-541`
- **Impact** — For each nonempty pair, preflight holds full byte vectors for copied assets until comparison completes. For a single skill, H nonempty harnesses copying B bytes require roughly H × B bytes for those payloads alone, even with disjoint destinations. Add and update then render their typed pairs again. A repeated read also separates what was checked from what is applied.
- **Effort and risk** — M · MED, retain the collision guarantee and deterministic error order. **Confidence** — HIGH.
- **Fix sketch** — Retain one checked render result per pair and a shared inventory for immutable asset sources. Compare distinct producers only when destinations overlap. Stream large copies and preserve exact-byte equality when deduplicating.
- **Decisive check** — Vary one and five harnesses over the same large asset. Record peak resident memory, render counts and bytes read. Require unchanged conflict and late-render error behavior before evaluating savings.
- **Ownership and disposition** — SKP-I002/I005 and `c092b75`. The earlier EPIC-L follow-up at line 285 is overtaken for stable per-skill render errors. Preserve that preflight when removing duplicate work.

<a id="c-03"></a>

### [C-03] Validation repeats parsing, discovery and error scans

- **Evidence** — `src/validator/mod.rs:179-188,219-225,263-278,296-335,350-359,429-431`, `src/validator/syntax.rs:20-23`, `src/validator/variables.rs:28-40`, `src/validator/macros.rs:33-45`, `src/router/mod.rs:240`, `src/engine/mod.rs:209`, `Cargo.lock:763-765`
- **Impact** — Each valid disk template is compiled separately for syntax, variables and macros per pair. Each call to [MiniJinja 2.21’s undeclared-variable method](https://github.com/mitsuhiko/minijinja/blob/2.21.0/minijinja/src/template.rs#L425-L435) parses the source again. Build rediscovers extras at validation, collision and rendering. Determining pair success rescans accumulated errors, potentially quadratic on many failing pairs.
- **Effort and risk** — M · LOW, separate static facts from pair-specific context. **Confidence** — HIGH.
- **Fix sketch** — Collect source and reference facts once per input per invocation. Apply effective variables, macros and limits per harness. Compare the error vector length before and after the pair, or return a pair-local result.
- **Decisive check** — Count source reads, parse calls and visits for 5, 20 and 200 skills with one and five harnesses. Include many invalid pairs and compare the exact error set. Check helper, override and conditional output behavior before adopting the optimization.
- **Ownership and disposition** — SKP-B002/B003 and `.constitution/architecture/risks.md:10`. Preserve synchronous execution and batch diagnostics. No latency limit or need for parallel rendering was established.

<a id="e-03"></a>

### [E-03] Build, add and update each decide file ownership differently

- **Evidence** — `src/router/mod.rs:169-222,328-440,485-552`, `src/distribution/install.rs:482-544,732-828,834-942`, `src/distribution/update.rs:548-584,604-610,902-1001`, `src/router/overwrite.rs:119-181`, `src/validator/mod.rs:296`, `src/engine/mod.rs:209`, `.constitution/architecture/boundaries.yaml:47-78,143-166`
- **Impact** — Build inventories possible paths. Typed add and update share a byte-comparison preflight. Update then reconstructs file decisions from hashes and directory sets. Each knows a different subset of files and decisions. This explains A-03, A-04, A-14 and B-04. A new output kind must be propagated through multiple independent policies.
- **Effort and risk** — L · HIGH, migrate operation by operation behind behavior checks. **Confidence** — HIGH.
- **Fix sketch** — Retain the shared preflight in one crate and preserve distinct source staging, build and installation policies. Give the router a typed inventory of generated, copied and aggregate outputs with destination, origin, owners and a comparison method. Gate preview and application on a checked inventory. Return applied, shared, declined and retained results so state follows disk.
- **Decisive check** — Introduce one conditional extra file and an asset under a shared location. Require one disposition per path across preview, apply, persisted state and subsequent remove. A test that removes a producer from any one path must fail.
- **Ownership and disposition** — ADR-0003/0004/0005, BND-07/09 and [issue 24](https://github.com/Tuvren/skillprism/issues/24). Treat this as the common design behind the linked corrections, with no second backlog or wholesale rewrite. E-04 distinguishes logical pipeline edges from Rust imports.

<a id="g-02"></a>

### [G-02] The developer shell always selects Linux AMD64 Hugo

- **Evidence** — `devenv.nix:7-22,38-43`, `.github/workflows/deploy-site.yml:19-44`, `.constitution/tech-spec/guidelines.md:208-215`, `README.md:59-66`
- **Impact** — The shell fetches a Linux AMD64 Hugo archive independently of host and invokes it at entry. The Linux deploy job uses the correct archive. A native macOS development environment cannot use that executable directly.
- **Effort and risk** — S · LOW, keep the deployed Hugo version fixed. **Confidence** — HIGH.
- **Fix sketch** — Choose a version-matched artifact per intended development host, or document the restricted shell support and the native docs path. Preserve the pinned site version.
- **Decisive check** — On each declared development host verify the selected architecture, Hugo version and site build. Check the three schema files against their sources.
- **Ownership and disposition** — SKP-A001 and the reproducibility statement in guidelines. NFC-01 governs the product binary. The shell mismatch does not imply failed macOS product releases. F-04 addresses the reproducibility of the Linux archive separately.

<a id="a-26"></a>

### [A-26] Short commit identifiers are sent as complete fetch references

- **Evidence** — `src/distribution/network.rs:109-118,176-190,315-322`, `src/distribution/list.rs:67-74`, `src/distribution/source.rs:252-288`
- **Impact** — The classifier accepts 7–39 hexadecimal characters as a pin. The fetch step passes that abbreviation to the remote without resolving it. [Git fetch](https://git-scm.com/docs/git-fetch) specifies a full object name for an object refspec. A short id that is neither a named ref nor resolved locally cannot be relied on to fetch a non-tip commit. The load-bearing assumption is that a remote will expand a local shorthand.
- **Effort and risk** — S · MED, retain compatibility for supported source forms. **Confidence** — MED.
- **Fix sketch** — Require the full object id for an explicit remote commit with a useful diagnostic, or define and test unique resolution first. Keep display abbreviations separate from fetch inputs.
- **Decisive check** — Route a recognized remote spelling to a controlled Git repository with two commits and no matching named ref. Compare a full non-tip id, its short prefix and a branch. A literal `file://` URL with a fragment would miss this parser branch.
- **Ownership and disposition** — SKP-I002 and `b7de0a8` rounds 3 and 15. The accepted ambiguity of hexadecimal branch names is distinct from whether an abbreviated fetch works.

<a id="a-30"></a>

### [A-30] A subprocess deadline can expire while output readers are still waiting

- **Evidence** — `src/distribution/network.rs:30-36,324-332,365-371,422-431,446-508,683-744`, `.constitution/tech-spec/adrs/ADR-0008-network-layer-for-distribution.md:48-52`
- **Impact** — The deadline loop ends when the direct child exits. The two reader joins then wait without a deadline. If a helper keeps a pipe’s write end open, [Rust’s read-to-end operation](https://doc.rust-lang.org/std/io/trait.Read.html#method.read_to_end) can still be waiting for [end of file](https://man7.org/linux/man-pages/man7/pipe.7.html). The risk depends on inherited pipe lifetime. No overrun was observed.
- **Effort and risk** — M · MED, preserve diagnostic output and child cleanup. **Confidence** — MED.
- **Fix sketch** — Make process completion include output collection under one bounded lifecycle. Handle read and join failures explicitly so truncated output cannot be accepted as a complete response. Keep optional client refresh behavior in F-01 in scope when defining cancellation.
- **Decisive check** — Use an offline fixture whose direct process exits while a helper briefly holds an output stream. Give the fixture an independent watchdog that always releases the stream. Assert bounded completion, output, cleanup and retry. Include a direct child that stays alive past the deadline, large normal output and a nonzero exit.
- **Ownership and disposition** — SKP-I002/I005 and ADR-0008. HTML lines 806–810 point to missing failure-path evidence. This conditional overrun is a source-derived hypothesis. The two network tests cover successful Git metadata queries.

<a id="d-07"></a>

### [D-07] The mobile navigation state can outlive the mobile layout

- **Evidence** — `site/layouts/docs/baseof.html:17-50`, `site/assets/css/main.css:469-477,650-663`, `site/layouts/_partials/sidebar.html:1-21`, `site/scripts/desktop-stress.ts:1-19,32-44,64-89`, `site/scripts/visual-capture.ts:1-8,18-31`, `AGENTS.md:19-21`
- **Impact** — Opening the drawer locks scrolling and shows the backdrop. Resizing above 960px changes the layout without clearing those states. At mobile width, translating the closed sidebar offscreen also leaves ordinary links eligible for keyboard focus. The existing screenshots and desktop geometry checks do not exercise these transitions. Unless `PREVIEW_BASE` is set, the visual helpers use port 1314 while the documented [Hugo default](https://gohugo.io/commands/hugo_server/) is 1313. The `docs-full` capture uses viewport defaults without [Puppeteer’s full-page option](https://pptr.dev/api/puppeteer.screenshotoptions).
- **Effort and risk** — S · LOW, retain normal desktop navigation. **Confidence** — MED.
- **Fix sketch** — Reset open state on breakpoint changes. Keep hidden navigation out of the tab order and restore focus on close. Document one preview address, check the navigation response and page markers, and explicitly request full-page capture when intended.
- **Decisive check** — Drive the tutorial at 390px, open the drawer, resize to 1280px and back, then exercise Tab, Escape and link activation. Capture focus, expanded state, backdrop visibility and restored scrolling. A wrong address or page must fail the check. No browser interaction was performed in this audit.
- **Ownership and disposition** — Site maintainers. `ae1d266` introduced the interaction and styling. `eb6d8b3` updated the verification context. Extend the existing visual helpers separately from Rust verification.

<a id="f-02"></a>

### [F-02] The dependency inventory omits two direct packages

- **Evidence** — `Cargo.toml:15-36`, `Cargo.lock:626-627,1149-1150,1185-1205`, `.constitution/tech-spec/stack.yaml:36-204`, `.constitution/reports/2026-10-07-reconciliation-3.yaml:24`, `.constitution/reports/2026-10-07-reconciliation-4.yaml:12`
- **Impact** — The inventory names 15 of 17 distinct direct Cargo packages. Every listed Cargo version matches. Missing are `serde_json` 1.0.150 and development-only `jsonschema` 0.49.4. The minor-pinning prose is ambiguous. [Cargo’s default requirements](https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html#default-requirements) permit the declared MiniJinja 2.20 to resolve to 2.21.0.
- **Effort and risk** — S · LOW, reconcile metadata without changing the dependency graph. **Confidence** — HIGH.
- **Fix sketch** — Finish the two existing Stage 3 routes and compare the direct names, roles and resolved versions in both directions. Specify what the lockfile freezes versus what a dependency requirement permits.
- **Decisive check** — Compare the inventory to the root package’s locked dependencies and manifest sections. An omitted direct package and an incorrect recorded version must be distinguishable. Duplicated transitive versions alone should not fail the check.
- **Ownership and disposition** — SKP-L004/M001 and the two reconciliation records above. This is manual set comparison. The validator stopped before TS-004.

<a id="e-04"></a>

### [E-04] An unused harness re-export obscures module ownership

- **Evidence** — `src/types/harness.rs:15-20`, `src/types/mod.rs:15-24`, `src/registry/mod.rs:15-21`, `src/registry/types.rs:23-31`, `src/resolver/mod.rs:18-25`, `src/engine/context.rs:17-18`, `.constitution/tech-spec/adrs/ADR-0003-single-crate.md:18-31`
- **Impact** — Shared types re-export the registry’s `HarnessDefinition` under two unused-import allowances. The registry imports configuration errors back from shared types. Actual consumers use the registry. This reciprocal source reference teaches a second ownership route without a caller. All of it lives inside one binary crate.
- **Effort and risk** — S · LOW, keep the real type owner and public CLI stable. **Confidence** — HIGH.
- **Fix sketch** — Retire the unused forwarding path after checking all targets. Document producer-owned types and distinguish allowed data dependencies from side effects. Check actual module access, including fully qualified calls, before enforcing any import policy.
- **Decisive check** — Confirm all current consumers still use the registry. Verify that a deliberately disallowed cross-module call is caught both as an import and through a qualified path. Keep test helpers distinct from production edges.
- **Ownership and disposition** — ADR-0003 and SKP-G008. The latter already removed a broad suppression. Coordinate `AGENTS.md:96` and `.constitution/tech-spec/guidelines.md:163-164` with the current owner. HTML lines 751–753 establish the question. A crate split is unnecessary.

<a id="h-04"></a>

### [H-04] The site rewrite removed parts of the editor setup contract

- **Evidence** — `.constitution/tasks/completed/EPIC-M-published-json-schemas.yaml:147-159`, `README.md:26-59`, `site/content/docs/reference/project-config.md:8`, `site/content/docs/reference/skill-yaml.md:10`, `site/content/docs/reference/harness.md:10`, `site/content/docs/tutorials/compile-a-skill.md:54-67`
- **Impact** — SKP-M004’s reference pages were to display their modelines and the README was to provide all three links. The current references link the schemas but omit the snippets. The tutorial covers only project and skill. The earlier [harness page](https://github.com/Tuvren/skillprism/blob/edd01a6aef5add0e9fb44cdc3cf675b7532cecb2/site/content/docs/harnesses.md#L32-L49) and [README](https://github.com/Tuvren/skillprism/blob/edd01a6aef5add0e9fb44cdc3cf675b7532cecb2/README.md#L67-L75) contained the missing setup.
- **Effort and risk** — S · LOW, retain the current information architecture. **Confidence** — HIGH.
- **Fix sketch** — Restore one maintained setup example per file kind or explicitly supersede the former requirement with a linked central guide. Reuse the scaffold schema URLs. Keep format-versioned publication.
- **Decisive check** — Extract modelines from the actual pages and compare them to scaffolded files and schema ids. Keep the independent live byte comparison. Include the harness reference.
- **Ownership and disposition** — SKP-M004 and its editor follow-up at `.constitution/tasks/completed/EPIC-M-published-json-schemas.yaml:179`. Commit `eb6d8b3` reorganized documentation. The schemas themselves remain published.

<a id="i-01"></a>

### [I-01] The archived Cargo publication criterion lacks delivery evidence

- **Evidence** — `.constitution/tasks/completed/EPIC-H-release-readiness.yaml:180-203`, `.constitution/tasks/changelog.yaml:130`, `AGENTS.md:53-68`, `CHANGELOG.md:99`
- **Impact** — SKP-H008 asks for a matching published crate. The closeout marks completion. Both changelogs describe dry-run readiness. On 2026-12-28 both the [crates.io record](https://crates.io/api/v1/crates/skillprism) and [Cargo index entry](https://index.crates.io/sk/il/skillprism) returned HTTP 404. Cargo installation from source and published npm and GitHub artifacts are separate outcomes.
- **Effort and risk** — S · LOW for a decision, publication is a separate owner action. **Confidence** — HIGH.
- **Fix sketch** — Ask the existing release owner to supply the crates.io package and version evidence or explicitly retire the publication clause. Describe the crate as a CLI binary and keep release authority unchanged.
- **Decisive check** — Require the package name and matching version at the agreed registry, or a sourced retirement decision. Verify that public instructions list only supported channels.
- **Ownership and disposition** — SKP-H008 and `8357d1b` reserve Cargo publication for the owner. The finding is missing delivery or retirement evidence. This report grants no authority to publish.

<a id="g-03"></a>

### [G-03] The Pages deployment drops its environment link

- **Evidence** — `.github/workflows/deploy-site.yml:51-59`
- **Impact** — The environment URL reads `steps.deployment.outputs.page_url`, but the deploy step has no id. The [steps context](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts#steps-context) exposes identified steps. The [recorded deployment](https://api.github.com/repos/Tuvren/skillprism/deployments/7931993186/statuses) succeeded with an empty environment URL.
- **Effort and risk** — S · LOW, assign the referenced step id. **Confidence** — HIGH.
- **Fix sketch** — Assign the referenced id to the deployment step and validate expressions against declared step ids.
- **Decisive check** — Inspect the next ordinary Pages deployment for a nonempty environment URL resolving to the site. No extra deployment is needed for the audit.
- **Ownership and disposition** — Site delivery under SKP-I007/M002. The deployed pages and schema resources were reachable.

<a id="d-08"></a>

### [D-08] The example server helper can block while waiting for readiness

- **Evidence** — `examples/README.md:3-6,28-31`, `examples/skills/webapp-testing/SKILL.md:18-23,44-55`, `examples/skills/webapp-testing/scripts/with_server.py:23-32,63-101`
- **Impact** — The helper starts a long-lived process with both output pipes captured and never drains them. A verbose server can fill a [Python subprocess pipe](https://docs.python.org/3/library/subprocess.html#subprocess.Popen.wait) before it becomes ready and hit the default 30-second readiness timeout. The example also mandates a network-idle delay that [Playwright discourages for readiness](https://playwright.dev/python/docs/api/class-page#page-wait-for-load-state). The failure depends on server log volume.
- **Effort and risk** — S · LOW, constrain changes to the teaching fixture. **Confidence** — MED.
- **Fix sketch** — Let output flow to an appropriate sink or drain it while the process runs. Prefer a visible application condition for readiness. Preserve upstream attribution and the example’s limited purpose.
- **Decisive check** — Use a fixture that emits enough startup output to exceed pipe capacity, then exposes a ready element while background requests continue. Check startup, command exit and cleanup.
- **Ownership and disposition** — Examples under `7bf287d`. These are demonstration assets. The compiler’s obligation is faithful copying, so this ranks below product fixes and creates no template-testing framework.

## Category J findings and record dispositions

Each entry assesses the current statement and the implementation shape independently of migration provenance. **Settles** means there is repository evidence for the stated premise, with any narrower limits identified. **Contradicts** identifies an incompatible part of the contract, including deliberate supersessions. **Open** identifies a remaining explicit condition. These are evidence recommendations for the owning stage. The costs below cover routing and recording evidence only. The linked behavior changes carry their own estimates. Each record uses its original identifier, or its path when the sidecar has no id field.

| # | Record | Category | Disposition | Impact | Effort | Risk | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|
| [J-01](#j-01) | `CAP-001` | J | Settles | Low | S | LOW | HIGH | [`engine/mod.rs:108`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/engine/mod.rs#L108-L155) |
| [J-02](#j-02) | `CAP-002` | J | Contradicts | Medium | S | LOW | HIGH | [`loader/project.rs:272`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/loader/project.rs#L272-L302) |
| [J-03](#j-03) | `CAP-003` | J | Settles | Low | S | LOW | HIGH | [`loader/project.rs:68`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/loader/project.rs#L68-L98) |
| [J-04](#j-04) | `CAP-004` | J | Settles | Low | S | LOW | HIGH | [`engine/mod.rs:250`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/engine/mod.rs#L250-L281) |
| [J-05](#j-05) | `CAP-005` | J | Contradicts | Medium | S | LOW | HIGH | [`claude.yaml:17`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/builtin_harnesses/claude.yaml#L17-L26) |
| [J-06](#j-06) | `CAP-006` | J | Contradicts | Medium | S | LOW | HIGH | [`validator/mod.rs:253`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/validator/mod.rs#L253-L278) |
| [J-07](#j-07) | `CAP-007` | J | Settles | Low | S | LOW | HIGH | [`registry/mod.rs:179`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/registry/mod.rs#L179-L214) |
| [J-08](#j-08) | `CAP-008` | J | Settles | Low | S | LOW | HIGH | [`registry/mod.rs:58`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/registry/mod.rs#L58-L99) |
| [J-09](#j-09) | `CAP-009` | J | Settles | Low | S | LOW | HIGH | [`registry/mod.rs:63`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/registry/mod.rs#L63-L99) |
| [J-10](#j-10) | `CAP-010` | J | Contradicts | Medium | S | LOW | HIGH | [`cli.rs:474`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/cli.rs#L474) |
| [J-11](#j-11) | `CAP-011` | J | Contradicts | Medium | S | LOW | HIGH | [`cli.rs:48`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/cli.rs#L48-L65) |
| [J-12](#j-12) | `CAP-012` | J | Settles | Low | S | LOW | HIGH | [`cli.rs:814`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/cli.rs#L814-L867) |
| [J-13](#j-13) | `CAP-013` | J | Contradicts | Medium | S | LOW | HIGH | [`scaffold/project.rs:25`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/scaffold/project.rs#L25-L52) |
| [J-14](#j-14) | `CAP-014` | J | Settles | Low | S | LOW | HIGH | [`cli.rs:945`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/cli.rs#L945-L954) |
| [J-15](#j-15) | `CAP-015` | J | Contradicts | Medium | S | LOW | HIGH | [`diff.rs:118`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/router/diff.rs#L118-L120) |
| [J-16](#j-16) | `BND-01` | J | Settles | Low | S | LOW | HIGH | [`main.rs:43`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/main.rs#L43-L62) |
| [J-17](#j-17) | `BND-02` | J | Contradicts | Medium | S | LOW | HIGH | [`loader/project.rs:28`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/loader/project.rs#L28-L38) |
| [J-18](#j-18) | `BND-03` | J | Contradicts | Medium | S | LOW | HIGH | [`registry/mod.rs:57`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/registry/mod.rs#L57-L98) |
| [J-19](#j-19) | `BND-04` | J | Contradicts | Medium | S | LOW | HIGH | [`resolver/mod.rs:65`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/resolver/mod.rs#L65-L105) |
| [J-20](#j-20) | `BND-05` | J | Contradicts | Medium | S | LOW | HIGH | [`validator/mod.rs:203`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/validator/mod.rs#L203-L231) |
| [J-21](#j-21) | `BND-06` | J | Contradicts | Medium | S | LOW | HIGH | [`engine/mod.rs:35`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/engine/mod.rs#L35-L42) |
| [J-22](#j-22) | `BND-07` | J | Settles | Low | S | LOW | HIGH | [`router/mod.rs:349`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/router/mod.rs#L349-L369) |
| [J-23](#j-23) | `BND-08` | J | Settles | Low | S | LOW | HIGH | [`cli.rs:939`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/cli.rs#L939-L963) |
| [J-24](#j-24) | `BND-09` | J | Settles | Low | S | LOW | HIGH | [`install.rs:163`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/distribution/install.rs#L163-L225) |
| [J-25](#j-25) | `BND-10` | J | Settles | Low | S | LOW | HIGH | [`installed.rs:215`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/state/installed.rs#L215-L258) |
| [J-26](#j-26) | `contracts/cli.meta.yaml` | J | Open | Medium | S | LOW | HIGH | [`cli.rs:1054`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/cli.rs#L1054-L1092) |
| [J-27](#j-27) | `data-models/domain-model.meta.yaml` | J | Settles | Low | S | LOW | HIGH | [`types/project.rs:21`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/src/types/project.rs#L21-L31) |
| [J-28](#j-28) | `Node` | J | Settles | Low | S | LOW | HIGH | [`package.json:20`](https://github.com/Tuvren/skillprism/blob/cd293c07ad110fcf16f36ea2da4ed94d4a9caa1f/npm/package.json#L20-L22) |

<a id="j-01"></a>

### [J-01] Per-harness compilation

- **Record** — `CAP-001` · Settles · `.constitution/prd/capabilities.yaml:2`
- **Evidence** — `src/engine/mod.rs:108-155`, `src/engine/context.rs:115-124`, `tests/examples.rs:137-170,305-356`
- **Impact** — The renderer consumes pair-specific variables and macro content. The examples check different results for one source.
- **Ownership and disposition** — Product. Accept repository evidence for compilation and explicitly qualify empty pair suppression. Keep E-01 and A-23 as separate correctness gaps.

<a id="j-02"></a>

### [J-02] An asset subtree can contain templates

- **Record** — `CAP-002` · Contradicts · `.constitution/prd/capabilities.yaml:11`
- **Evidence** — `src/loader/project.rs:272-302`, `src/router/write.rs:83-104`, `tests/rendered_templates.rs:59-117`, `tests/examples.rs:174-240`
- **Impact** — A folder-wide reading of the unchanged rule is stale. Ordinary assets retain bytes, while `.j2` files render and lose their suffix. More directory names are supported than the two examples.
- **Ownership and disposition** — Product. Update the product statement and copy flow to reflect `27a7a24`. Preserve the static-byte proof. A-20 gives a separate case where even a static leaf can be missed.

<a id="j-03"></a>

### [J-03] Child-wins merge in project compilation

- **Record** — `CAP-003` · Settles · `.constitution/prd/capabilities.yaml:20`
- **Evidence** — `src/loader/project.rs:68-98,167-174,215-219,377-385,1130-1159`, `src/types/project.rs:110-117`
- **Impact** — The loader merges group values, then the leaf replaces matching keys. The target override applies last. Recursing through marked groups propagates the accumulated map.
- **Ownership and disposition** — Product. Accept for build and record transitive behavior against `risks.md:5`. A-10 describes the separate failure when staging the same project for install.

<a id="j-04"></a>

### [J-04] Configured inline sidecars render

- **Record** — `CAP-004` · Settles · `.constitution/prd/capabilities.yaml:29`
- **Evidence** — `src/engine/mod.rs:250-281,460-484`, `src/router/mod.rs:805-843`, `site/content/docs/reference/harness.md:128-136`
- **Impact** — Separate tests show engine rendering and routing of a constructed sidecar. The built-in support flag alone declares no files.
- **Ownership and disposition** — Product. Keep the generic mechanism. Avoid inferring a missing vendor template from a capability flag. Apply A-04 and A-22 to the actual output path.

<a id="j-05"></a>

### [J-05] Built-in arrays differ from the two documented plugin contracts

- **Record** — `CAP-005` · Contradicts · `.constitution/prd/capabilities.yaml:38`
- **Evidence** — `src/builtin_harnesses/claude.yaml:17-26`, `src/builtin_harnesses/codex.yaml:17-26`, `src/router/manifest.rs:63-84`, `tests/manifest_json.rs:83-98`
- **Impact** — The implementation produces arrays at skillprism-specific locations. The current documented plugin contracts differ in structure and location, as checked in D-02.
- **Ownership and disposition** — Product. Product must identify the intended consumer or narrow the registration promise. Keep JSON aggregation and distinguish this from direct skill discovery.

<a id="j-06"></a>

### [J-06] Fail-on-undefined does not cover every origin

- **Record** — `CAP-006` · Contradicts · `.constitution/prd/capabilities.yaml:47`
- **Evidence** — `src/validator/mod.rs:253-278`, `src/validator/macros.rs:42-52`, `src/engine/mod.rs:250-293`
- **Impact** — Unknown references in inline output and a literal subscript on the harness can pass with missing content. A-22 and A-23 identify the two mechanisms.
- **Ownership and disposition** — Product. Retain the failure requirement for unknown references. Keep optional fields and the proposed filter behavior explicit. Do not mark the universal guarantee delivered.

<a id="j-07"></a>

### [J-07] Five built-in definitions ship

- **Record** — `CAP-007` · Settles · `.constitution/prd/capabilities.yaml:56`
- **Evidence** — `src/registry/mod.rs:179-214,310-329`, `src/resolver/mod.rs:147-158`, `src/validator/spec.rs:89-164`, `tests/skills_cli_compliance.rs:176-217`, `src/registry/types.rs:49-75`
- **Impact** — Five embedded definitions supply the local capability and limit data. The compatibility fixture checks the chosen harness directory subset.
- **Ownership and disposition** — Product. Accept the shipped catalog against the pinned contract. Keep external discovery and changing vendor support separate from presence of the files.

<a id="j-08"></a>

### [J-08] A user definition replaces a built-in

- **Record** — `CAP-008` · Settles · `.constitution/prd/capabilities.yaml:65`
- **Evidence** — `src/registry/mod.rs:58-99,332-357`, `site/content/docs/reference/harness.md:10-14`
- **Impact** — A complete user definition replaces the embedded definition using its declared id. The filename alone does not define the identity.
- **Ownership and disposition** — Product. Accept replacement semantics under SKP-A004. Correct the merge wording in the architecture flow. A-19 covers duplicate user definitions.

<a id="j-09"></a>

### [J-09] Projects can add a new harness

- **Record** — `CAP-009` · Settles · `.constitution/prd/capabilities.yaml:74`
- **Evidence** — `src/registry/mod.rs:63-99`, `src/scaffold/harness.rs:22-51`, `tests/integration.rs:609-655`, `tests/distribution.rs:717-775`
- **Impact** — A new id is scaffolded, loaded and used for build and add. No binary change is necessary for a project-local definition.
- **Ownership and disposition** — Product. Accept the extension point. D-01 limits what the existing lifecycle test proves after leaving the project.

<a id="j-10"></a>

### [J-10] Build is compile-only

- **Record** — `CAP-010` · Contradicts · `.constitution/prd/capabilities.yaml:83`
- **Evidence** — `src/cli.rs:474,530`, `src/router/paths.rs:50-60`, `tests/integration.rs:777-815`, `CHANGELOG.md:55-57,69-73`
- **Impact** — The pipeline selects `Dist` and writes under `dist/<harness>/<skill>`. The old project-default deployment statement would send maintainers to the wrong writer.
- **Ownership and disposition** — Product. Honor `16782e5` and `325fcf4`. Reconcile JOB-06 and `flow-build-project` through the existing distribution product revision. Keep live writes in the installer.

<a id="j-11"></a>

### [J-11] Build rejects the former scope switch

- **Record** — `CAP-011` · Contradicts · `.constitution/prd/capabilities.yaml:92`
- **Evidence** — `src/cli.rs:48-65,84-94,1164-1167`, `tests/integration.rs:1077-1089`, `site/content/docs/reference/cli.md:28-39`
- **Impact** — Harness selection belongs to build. Project and user scope belong to distribution. Clap rejects the old build option.
- **Ownership and disposition** — Product. Correct `flow-deploy-user`, the validation meter for scope and related prose under the same product revision. Reinstating the switch would reverse the explicit v0.2 decision. Strengthen the CLI assertion to check exit 2 and the rejected flag.

<a id="j-12"></a>

### [J-12] Validation is a separate read-only pipeline

- **Record** — `CAP-012` · Settles · `.constitution/prd/capabilities.yaml:101`
- **Evidence** — `src/cli.rs:814-867`, `src/validator/mod.rs:179-196,219-278`, `tests/rendered_frontmatter.rs:87-96`, `tests/rendered_templates.rs:141-193`
- **Impact** — Validation loads, resolves, checks syntax and references, and reports errors without entering the writer. The check is present even though some references escape it.
- **Ownership and disposition** — Product. Accept the phase boundary. Track coverage under CAP-006. Preserve the architecture and ADR prerequisites for SKP-L005.

<a id="j-13"></a>

### [J-13] Project init leaves custom harnesses on demand

- **Record** — `CAP-013` · Contradicts · `.constitution/prd/capabilities.yaml:110`
- **Evidence** — `src/scaffold/project.rs:25-52,63-75`, `src/scaffold/harness.rs:30-35`, `.constitution/reports/2026-10-07-reconciliation.yaml:5-13`, `CHANGELOG.md:62`
- **Impact** — The project creates a config and sample. An explicit assertion excludes the old empty `harnesses/` placeholder. The separate harness command creates it when needed.
- **Ownership and disposition** — Product. Use the existing EPIC-J product correction, missing architecture flow and recipe routes. Keep the current noninteractive default and the unchanged terminal selection policy.

<a id="j-14"></a>

### [J-14] Single-skill scaffold follows the configured directory

- **Record** — `CAP-014` · Settles · `.constitution/prd/capabilities.yaml:119`
- **Evidence** — `src/cli.rs:945-954`, `src/scaffold/skill.rs:24-61,87-115,160-175`, `tests/integration.rs:609-655`
- **Impact** — The command finds the project and creates a skill and resource placeholders under its configured directory.
- **Ownership and disposition** — Product. Accept current behavior as evidence. Preserve B-03 and A-21 as separate retry and serialization problems.

<a id="j-15"></a>

### [J-15] Preview cannot always compare the existing destination

- **Record** — `CAP-015` · Contradicts · `.constitution/prd/capabilities.yaml:128`
- **Evidence** — `src/router/diff.rs:45-65,118-120`, `src/router/mod.rs:418-429,485-552`, `src/cli.rs:547-553,740-744`, `tests/integration.rs:948-993`
- **Impact** — Preview exists and avoids normal build writes. A non-UTF-8 existing text destination is reported as absent, and copied files are outside the comparison. The latter matters to the broader every-file flow.
- **Ownership and disposition** — Product. Retain the preview guarantee and route the missing comparisons through A-15. A-02 concerns a separate state-initialization path for update.

<a id="j-16"></a>

### [J-16] CLI entry and dispatch

- **Record** — `BND-01` · Settles · `.constitution/architecture/boundaries.yaml:2`
- **Evidence** — `src/main.rs:43-62`, `src/cli.rs:34-83,266-371`, `src/distribution/remove.rs:46-55`
- **Impact** — Clap and dispatch live in `cli.rs`. Runtime selection checks also occur within commands. The man-page sentinel goes through main before normal parsing.
- **Ownership and disposition** — Architecture. Accept the boundary. Include completions, the sentinel and the split between syntax and runtime validation in the map.

<a id="j-17"></a>

### [J-17] The loader returns no user registry

- **Record** — `BND-02` · Contradicts · `.constitution/architecture/boundaries.yaml:14`
- **Evidence** — `src/loader/project.rs:28-38`, `src/types/project.rs:163-171`, `src/cli.rs:693-704`
- **Impact** — The returned project contains configuration, skills and root. The CLI separately asks the registry to read the definition directory before the project load.
- **Ownership and disposition** — Architecture. Remove the override-discovery handoff from the loader contract and `flow-override-harness`. Keep project parsing and group merge here.

<a id="j-18"></a>

### [J-18] Registry owns override I/O and replacement

- **Record** — `BND-03` · Contradicts · `.constitution/architecture/boundaries.yaml:25`
- **Evidence** — `src/registry/mod.rs:57-98`, `src/loader/mod.rs:15-24`, `.constitution/architecture/flows/flow-override-harness.md:28-34`
- **Impact** — The registry reads and replaces definitions itself. It uses a loader deserializer for diagnostics. That helper dependency does not mean the loader supplies definitions.
- **Ownership and disposition** — Architecture. Keep the deserializer dependency. Replace the loader-to-registry handoff with CLI-initiated registry loading and align the flow with `.constitution/tasks/completed/EPIC-A-foundation.yaml:108-110`. A-19 covers duplicate user ids.

<a id="j-19"></a>

### [J-19] Resolution has three result sets

- **Record** — `BND-04` · Contradicts · `.constitution/architecture/boundaries.yaml:36`
- **Evidence** — `src/resolver/mod.rs:65-105,275-341`, `src/cli.rs:709-729`, `tests/examples.rs:101-136`
- **Impact** — A project can produce resolved pairs, skips and fatal errors simultaneously. A binary pairs-or-errors contract cannot capture ordinary partial eligibility.
- **Ownership and disposition** — Architecture. Record the three outcomes and the CLI’s fatal gate. Preserve the existing build skips and distinguish the single-pair distribution policy in H-05.

<a id="j-20"></a>

### [J-20] Collection continues across pairs but misses independent errors

- **Record** — `BND-05` · Contradicts · `.constitution/architecture/boundaries.yaml:47`
- **Evidence** — `src/validator/mod.rs:179-196,203-231,263-278,616-645,737-751`
- **Impact** — An unreadable or syntactically invalid main file returns before independent metadata and extra-file checks. Other pairs still run. The absolute collect-every-error wording overstates the result.
- **Ownership and disposition** — Architecture. Keep batch collection. Probe a broken main plus independently invalid metadata and an extra template. Collect independent errors without cascading parse failures, or narrow the promised granularity. Preserve parse-only validation.

<a id="j-21"></a>

### [J-21] Rendering can omit a pair and returns manifests separately

- **Record** — `BND-06` · Contradicts · `.constitution/architecture/boundaries.yaml:58`
- **Evidence** — `src/engine/mod.rs:35-42,108-171`, `src/cli.rs:626-650`, `.constitution/architecture/changelog.yaml:18-19`
- **Impact** — The main render returns an optional bundle with rendered extra files. A separate call renders a manifest entry. The router aggregates by path.
- **Ownership and disposition** — Architecture. Update the returned shape and `containers.md:124` to the accepted split. Include the v0.5 extra files and v0.6 omission branch.

<a id="j-22"></a>

### [J-22] The router stages generated leaves individually

- **Record** — `BND-07` · Settles · `.constitution/architecture/boundaries.yaml:69`
- **Evidence** — `src/router/mod.rs:349-369,418-440,461-474,600-626`, `src/router/write.rs:19-44,73-103`
- **Impact** — The router resolves scope, returns written and skipped files and stages primary, sidecar and manifest output. It also copies assets. The broader every-file atomicity promise fails on ordinary copies.
- **Ownership and disposition** — Architecture. Accept the narrow generated-file responsibility only. Correct the stale return description in `containers.md:134` and keep B-04 open against `resilience.md:16-19`.

<a id="j-23"></a>

### [J-23] The scaffolder owns source creation

- **Record** — `BND-08` · Settles · `.constitution/architecture/boundaries.yaml:80`
- **Evidence** — `src/cli.rs:939-963`, `src/scaffold/project.rs:25-52`, `src/scaffold/skill.rs:24-61`, `src/scaffold/harness.rs:22-51`
- **Impact** — Project and single-skill creation exist. The scaffolder also owns explicit harness creation. The container description still mentions a placeholder. CLI dispatch still locates the project and skill creation reads its config.
- **Ownership and disposition** — Architecture. Route the missing init flow and `containers.md:142` correction through EPIC-J. Keep scaffold conflict handling separate from forced build writes.

<a id="j-24"></a>

### [J-24] Distribution reuses the compiler per typed leaf

- **Record** — `BND-09` · Settles · `.constitution/architecture/boundaries.yaml:91`
- **Evidence** — `src/distribution/install.rs:163-225,744-789,834-903,979-1014`, `src/distribution/update.rs:463-504`, `src/distribution/add.rs:128-138`, `src/distribution/list.rs:23-46`, `src/distribution/remove.rs:62-102`
- **Impact** — Distribution fetches, resolves, validates, renders and tracks typed leaves. Plain copies intentionally take a separate route. Reuse stops short of project-wide discovery and inheritance.
- **Ownership and disposition** — Architecture. Accept the existence and narrow reuse. Document the distinct input discovery and write policies. A-09/A-10 and E-03 trace the consequences. Add lifecycle flows under the existing product revision.

<a id="j-25"></a>

### [J-25] Versioned atomic install state

- **Record** — `BND-10` · Settles · `.constitution/architecture/boundaries.yaml:103`
- **Evidence** — `src/state/installed.rs:215-258,283-297,339-355,364-425,627-671,698-726,771-784`, `.constitution/tech-spec/data-models/installed.md:3-9`
- **Impact** — The store checks version, persists through a sibling rename and distinguishes project roots. The older two-field identity in `containers.md:162` is insufficient for project scope.
- **Ownership and disposition** — Architecture. Use the existing installed-state sidecar as evidence. Retain the single-writer limitation. An atomic store replacement cannot guarantee that the proposed record matches disk.

<a id="j-26"></a>

### [J-26] The actual tree is known, its required assertion is incomplete

- **Record** — `contracts/cli.meta.yaml` · Open · `.constitution/tech-spec/contracts/cli.meta.yaml:17`
- **Evidence** — `src/cli.rs:34-83,125-219,1054-1092`, `tests/skills_cli_compliance.rs:219-255`, `tests/integration.rs:927-946`
- **Impact** — All eight commands exist. The Bash test checks substrings in generated text and the compatibility tests cover selected help flags. Neither asserts the direct subcommand set on the clap tree as requested by `settles_when`.
- **Ownership and disposition** — Tech-spec. Preserve this record as assumed. Use `Cli::command().get_subcommands()` to assert the eight intended public subcommands with the help and sentinel conventions explicit. Keep parse and command behavior tests as independent evidence.

<a id="j-27"></a>

### [J-27] Current Rust types supersede the historical sketch

- **Record** — `data-models/domain-model.meta.yaml` · Settles · `.constitution/tech-spec/data-models/domain-model.meta.yaml:6`
- **Evidence** — `src/types/project.rs:21-31,48-117,163-171`, `src/loader/project.rs:68-99,1130-1159`, `src/engine/mod.rs:35-42,460-484`, `.constitution/tech-spec/data-models/domain-model.md:4-34`, `.constitution/tech-spec/data-models/domain-model.meta.yaml:6-8`, `src/resolver/mod.rs:256-300`, `src/validator/mod.rs:616-645`
- **Impact** — The live types are exercised through loading, resolution and rendering. Groups flatten into skills and the historical configuration fields have been retired. The companion describes its own limits.
- **Ownership and disposition** — Tech-spec. Accept the tested live model as repository evidence. Stage 3 should reconcile stale names at `.constitution/tech-spec/guidelines.md:162,279`. Keep the historical sketch labeled and avoid recreating `SkillGroup`, `ProjectConfig.name` or `ProjectConfig.harnesses_dir`.

<a id="j-28"></a>

### [J-28] The launcher declares a minimum runtime

- **Record** — `Node` · Settles · `.constitution/tech-spec/stack.yaml:13`
- **Evidence** — `npm/package.json:3-8,20-22`, `npm/bin/cli.mjs:1`, `.github/workflows/release.yml:127-130`
- **Impact** — The extra assumed bill-of-materials entry says Node 18 is a floor. The engines declaration confirms that fact. The Node 24 publication job cannot certify the floor.
- **Ownership and disposition** — Tech-spec. Accept only the declaration. F-03 and D-05 cover lifecycle support and executable behavior. This is additional to the 27 capability, boundary and contract records.

## Authority and existing obligations

The governing documents for this revision are the legacy Stage 1 records, the accepted decisions and later owner-approved changes where they supersede older text. The following reading distinguishes historical responsibility from active scheduling. `.constitution/tasks/critical-path.md:5-9,27-35` reports zero active epics. `tasks/epics/` contains only a placeholder. The derived view has no outstanding-obligations section. There are 13 archived epics with 67 tickets, 66 marked done and one deferred. No earlier audit file was present in the reports directory. No retained root migration report or recovery directory was found. Git provides the pre-conversion source.

### Decisions and routed work

| Authority | What remains binding or unresolved | Disposition |
|---|---|---|
| `.constitution/prd/changelog.yaml:10-12`, `.constitution/prd/out-of-scope/plugin-marketplace.md:7` | The operator reopened the four distribution commands. Stage 1 still lacks the associated capabilities, updated vocabulary and scope cleanup. | Reuse this product revision for the source, compile, live and installed-state distinction. Storefronts, publishing into marketplaces and marketplace discovery stay deferred. |
| `16782e5`, `325fcf4`, `CHANGELOG.md:55-56,69-73`, [owner issue 21](https://github.com/Tuvren/skillprism/issues/21), [owner issue 22](https://github.com/Tuvren/skillprism/issues/22) | Build targets `dist`. Live directories belong to distribution. `add` and `update` use the destination registry. | Correct stale records before deriving a scope change. The historical project-default build and build scope flag have been superseded. |
| [Original Epic I](https://github.com/Tuvren/skillprism/blob/54000fa4f7c764042ea7dca4b6e223d11f67c3fc/.constitution/tasks/completed/EPIC-I-distribution.md#L35-L47), [line 164](https://github.com/Tuvren/skillprism/blob/54000fa4f7c764042ea7dca4b6e223d11f67c3fc/.constitution/tasks/completed/EPIC-I-distribution.md#L164), `src/distribution/add.rs:69-80` | Conversion retained the index-install scenario without the deferral. The original also distinguishes materializing copies from build asset copying. | Preserve the deferral of the index and its acceptance scenario, `find` and `use`. Keep the distinct copy semantics. The [original absolute-path decision](https://github.com/Tuvren/skillprism/blob/54000fa4f7c764042ea7dca4b6e223d11f67c3fc/.constitution/tasks/completed/EPIC-I-distribution.md#L81-L87) accepts that moved projects can strand records. Preserve the single-writer model. Two simultaneous store writers can still lose changes. |
| `.constitution/reports/open-decisions.yaml:2-35` | **OD-01 remains proposed.** Undefined and none become YAML null, scalar strings, numbers and booleans become quoted strings, collections fail. | The project owner is the ruler. Preserve `src/engine/helpers.rs:41-78` and the distinction between empty text and missing values. H-02 addresses the prose. |
| `.constitution/reports/open-decisions.yaml:36-78` | **OD-02 remains proposed.** The schemas describe recommended strict input. Known coercion differences and the integral-float limitation are documented. | Preserve the owner’s decision point. The real-loader tests cover specific samples. They cannot prove universal equivalence. A-17 is a separate semantic issue. The compatibility guarantee needs an explicit exception for the known numeric ambiguity. |
| `.constitution/tasks/completed/EPIC-L-yaml-safe-rendering.yaml:228-268`, `.constitution/tasks/changelog.yaml:87-89` | **SKP-L005 is deferred.** Validation currently ends before rendering. | Architecture must first decide the validate flow. A corresponding ADR-0002 revision in tech-spec comes next if approved. No implementation ticket or new obligation is inferred here. |
| `.constitution/reports/2026-10-07-reconciliation.yaml:5-30,34-49` | EPIC-J routes CAP-013, the missing init flow and an init probe. Three fast-lane items were routed during overlapping scope. | The actual helper and global changes are present at `src/engine/helpers.rs:26-34,86-91`, `src/validator/variables.rs:37-75` and `tests/integration.rs:853-905`. Preserve `913fa1b`, `b7de20c` and `1f6258e` as delivery history. Routing alone cannot settle records. |
| `.constitution/reports/2026-10-07-reconciliation-2.yaml:5-27` | EPIC-K routed the diagnostic hook, conversion convention, dependency details and a failing-config recipe. | The hook is live at `src/main.rs:29-51`. Preserve the ADR-0007 update and missing recipe under Stage 3. G-06 covers remaining information loss. |
| `.constitution/reports/2026-10-07-reconciliation-3.yaml:5-34` | EPIC-L routed validation scope, filter registration, JSON convention, dependency and rendered-output recipe. | The filter and preflight exist. The separate build-and-manifest recipe and specification alignment remain with their original stages. |
| `.constitution/reports/2026-10-07-reconciliation-4.yaml:5-28`, `.constitution/tasks/completed/EPIC-M-published-json-schemas.yaml:210-228` | EPIC-M routed schema publication, dependency and field-coverage conventions. All three schema sidecars now contain settled repository evidence. | The old harness sidecar assumption has been replaced. Retain the format-v1 URL ruling at `.constitution/tasks/changelog.yaml:92`. Stage 3 still owns the publication convention and inventory. H-04 concerns the newer site rewrite. |
| `.constitution/tasks/changelog.yaml:1-11`, `CHANGELOG.md:3-28` | The recorded fast-lane boundary is `c092b75`. Later work includes the docs rewrite, general template suffixes, environment alignment and empty suppression. | Acknowledge `eb6d8b3`, `27a7a24`, `ac1ef7b` and `cd293c0` when reconciling. No active replacement or explicit retirement was found for the residual risks above. |

### Follow-up review

- **EPIC-J** — `.constitution/tasks/completed/EPIC-J-init-default-harnesses.yaml:100-122` leaves terminal selection unchanged. `init project` keeps an unselected terminal prompt and the noninteractive default (`src/cli.rs:910-930`). The separate `add` chooser displays detection as a hint without preselecting items (`src/distribution/add.rs:223-234`, SKP-I008/I010). The nonempty-project overlap is still present and B-03 extends it to the other scaffold commands.
- **EPIC-K** — `.constitution/tasks/completed/EPIC-K-config-diagnostics.yaml:161-168` identifies inconsistent missing-version wording and EOF labels. Compare `src/distribution/install.rs:693-700` with `src/loader/project.rs:454-457`. Preserve the old accepted error meaning while improving attribution. Keep the EOF case with diagnostics work and avoid inventing a source line.
- **EPIC-L** — `.constitution/tasks/completed/EPIC-L-yaml-safe-rendering.yaml:276-291` records eight follow-ups. Diagnostic forwarding remains open. Both typed add and update now pre-render the selected pairs for a skill at `src/distribution/install.rs:482-544,767` and `src/distribution/update.rs:604-610`. This supersedes the ordinary late-harness render claim for stable inputs. A misspelled filter can still survive syntax parsing, so a future static check can compare statically named filters against the enabled environment without rendering. Retain the OD-01 interim, the YAML 1.1 versus 1.2 consumer caveat, and the first-error manifest behavior at `src/cli.rs:637` and `src/router/manifest.rs:24-38`. The 64-level merge stop and quoted merge-key ambiguity remain at `src/engine/frontmatter.rs:184-227`. Exercise a non-string merged field at the depth boundary and a literal quoted mapping before changing those semantics.
- **EPIC-M** — `.constitution/tasks/completed/EPIC-M-published-json-schemas.yaml:171-180` leaves macro object openness, optional release-keyed snapshots, editor guidance and fixture attribution. Extra keys in macro objects are deliberately covered by `src/registry/types.rs:102-113,238` and documented at `site/content/docs/reference/harness.md:114`. Do not close them without a decision. Keep v1 ids stable. The syntax-error fixture arrived with M, so preserve that correction to SKP-M001’s attribution when reviewing history.
- **Earlier historical items** — The [four Epic C follow-ups](https://github.com/Tuvren/skillprism/blob/54000fa4f7c764042ea7dca4b6e223d11f67c3fc/.constitution/tasks/completed/EPIC-C-developer-experience.md#L5-L9) have code evidence for aggregation, CLI dispatch, override loading and unique staging names at `src/router/manifest.rs:20-60`, `src/cli.rs:274-371,693-704` and `src/router/write.rs:24-42`. ADR-0005’s old staging-name detail is obsolete. The orphan cleanup trade-off remains distinct. The [Epic I implementation history](https://github.com/Tuvren/skillprism/commit/b7de0a86cdf03a007d175d77c3a3af78627abd99) accepts extra work for annotated tags, hexadecimal branch ambiguity, unknown-name warnings on update and a gap around vanished sidecars. A-04, A-07 and A-24 identify specifically changed consequences.
- **Other non-goals** — Retain the six files under `.constitution/prd/out-of-scope/`. Alongside the narrowed marketplace boundary they defer assisted authoring, additional store packaging, runtime loading, a template assertion framework and a variable type system. The locked comparison at `tests/contracts/skills-cli-v1.7.1.json:2-21` excludes full upstream parity, symlink-store migration, lock sharing, the larger agent catalog and telemetry. The test recommendations concern this CLI’s observable behavior.
- **Verification ownership** — The only declared live recipes are at `.constitution/tech-spec/guidelines.md:26-48,302-304`. Their current scope and empty-list cleanup limitation are explicit. Keep the routed init, failing validation and manifest checks separate from the six stored smoke logs. Reconciliation’s stale-owner entries describe archived owners. The retained ticket ids, log bytes and merged artifacts supply historical context without conferring fresh proof.

## Assumption inventory beyond the detailed J records

Counting only standalone `certainty` fields at the target revision with `git grep -E '^[[:blank:]]*certainty: assumed[[:blank:]]*$' cd293c0 -- .constitution` yields **126** instances of `certainty: assumed` in **40** files. J-01 through J-27 cover 15 capabilities, 10 boundaries and two sidecars. J-28 covers the one remaining stack assumption. The tables here account for the other 98, including all 64 archived ticket markers. An accepted ADR can retain an assumed migration-provenance field. A historical ticket can likewise be marked done while its premise or evidence remains incomplete.

### Jobs and constraints

| Source record | Source-based disposition |
|---|---|
| JOB-01, `.constitution/prd/jobs.yaml:2-8` | Compilation exists, J-01 through J-05. Source-to-install equivalence is incomplete, A-09/A-10. |
| JOB-02, `.constitution/prd/jobs.yaml:9-15` | Custom definitions work, J-07 through J-09. Template-specific branches may still need author choices. |
| JOB-03, `.constitution/prd/jobs.yaml:16-22` | Dist preview and live update preview are separate. First installation lacks a corresponding full live preview. A-02/A-15/A-16 identify the current limitations. |
| JOB-04, `.constitution/prd/jobs.yaml:23-29` | Bootstrap and incremental creation work, J-13/J-14. Preserve the original EPIC-J route for the missing flow. |
| JOB-05, `.constitution/prd/jobs.yaml:30-36` | Config diagnostics and the validation gate exist. A-22/A-23 and J-20 limit the universal guarantee. |
| JOB-06, `.constitution/prd/jobs.yaml:37-43` | The one-flag deployment model has been superseded. Use J-10/J-11. Job priorities assigned during migration require product authority. |
| NFC-01, `.constitution/prd/constraints.yaml:2-11` | Three release archives exist. Native host startup evidence remains incomplete, D-06. No Windows requirement. |
| NFC-02, `.constitution/prd/constraints.yaml:12-21` | The native core remains local. `src/distribution/network.rs:109-173` implements the distribution exception and optional fallback. The Linux GNU target does not establish a fully static libc link. Keep launcher prerequisites separate. |
| NFC-03, `.constitution/prd/constraints.yaml:22-31` | EPIC-K improves locations. G-05/G-06 show incomplete help and diagnostic preservation. |
| NFC-04, `.constitution/prd/constraints.yaml:32-41` | Inline templates and inconsistent lookup rules leave gaps under the no-placeholder promise, A-22/A-23. |
| NFC-05, `.constitution/prd/constraints.yaml:42-51` | The primary overwrite guard exists. B-03/B-04 show remaining write paths. Preserve the documented command-specific flag meanings. |
| NFC-06, `.constitution/prd/constraints.yaml:52-61` | `src/router/paths.rs:32-60,64-98` has scope checks. Dist uses the project as its outer allowed base and the meter still names the removed target flag. Verify the narrower dist-only invariant on normal scoped fixtures. No universal confinement claim is made. |
| NFC-07, `.constitution/prd/constraints.yaml:62-71` | Inclusion at compile time supports release coupling, `src/registry/mod.rs:199-214`. |
| NFC-08, `.constitution/prd/constraints.yaml:72-81` | Adding a project-local definition needs no registration code. A new built-in also requires the id list and embed mapping at `src/registry/mod.rs:179,199-214`. Preserve the no-template-edit intent and distinguish it from a YAML-only shipping process. |

### Flow and decision inventory

All 12 flow files in `.constitution/architecture/flows/` carry their assumption at line 6. The mapping records the material evidence available now. Historical integration execution cannot be inferred from an assumed flow header.

| Flow file | Current interpretation |
|---|---|
| `flow-build-project.md:30-43` | Obsolete live write destination. Use J-10. |
| `flow-builtin-harness.md:25-29` | Embedding holds, with the real path under `src/builtin_harnesses/`. See J-07. |
| `flow-compile-template.md:29-52` | The main sequence holds. Include the resolver’s three outcomes, conditional renders and preflight, J-19/J-21. |
| `flow-copy-assets.md:43-54` | Asset directories have arbitrary names and contain both templates and static bytes. See J-02 and A-20. |
| `flow-deploy-user.md:26-47` | Obsolete build flag. Use the installer and actual anchors, J-11. |
| `flow-diff-output.md:25-46` | Dist preview differs in scope and file coverage. A-15. |
| `flow-fail-on-error.md:36-50` | Batch handling exists. Claims about missing lookups and every line number need qualification, A-22/A-23/G-06. |
| `flow-generate-manifest.md:29-39` | Per-pair entries precede router aggregation. The consumer decision remains with D-02. |
| `flow-generate-sidecar.md:30-43` | Inline templates are rendered inside engine output. Retention during update is separate, A-04. |
| `flow-merge-variables.md:34-42` | Child precedence holds in project compilation. Distribution ancestry is incomplete, A-10. |
| `flow-override-harness.md:25-39` | The registry reads and replaces whole definitions, J-17/J-18. |
| `flow-validate.md:27-51` | No engine participant. Keep the accepted parse-only boundary until the SKP-L005 decision. |

Each ADR under `.constitution/tech-spec/adrs/` has `status: accepted` at line 3 and an assumed ruling-reference field at lines 5–6. Repository evidence can corroborate implementation, but cannot supply missing historical approval.

| Decision | Evidence and remaining limits |
|---|---|
| ADR-0001 | Rust 2024 and the 1.85 minimum are current. Read the static-binary wording with NFC-02’s GNU qualification and ADR-0008. |
| ADR-0002 | MiniJinja and parse-only validation remain. Add the filter convention through EPIC-L. Replacing the engine would also touch `src/validator/syntax.rs:15-23`, `variables.rs` and `macros.rs`. |
| ADR-0003 | Single binary crate retained. E-03 proposes narrower module ownership inside it. |
| ADR-0004 | Synchronous stages retained. Network pipe drains in `src/distribution/network.rs:463-475` do not amount to an asynchronous rendering runtime. No performance threshold is binding. |
| ADR-0005 | Generated leaves and state use sibling rename. B-04 and A-03 address remaining regular copies. Preserve completed renames. |
| ADR-0006 | The YAML implementation matches the decision and the outcome of `.constitution/spikes/SPK-SKP-G006.md`. The older product appendix is nonbinding. |
| ADR-0007 | The startup reporter is present. Preserve the EPIC-K update route and fix G-06. |
| ADR-0008 | Git remains the required remote transport for distribution. F-01 identifies a changed upstream condition for the optional fallback. |

### Archived assumption index

All entries below live in `.constitution/tasks/completed/`. Each cell gives the exact ticket and the line carrying its assumed marker. The remaining three tickets, SKP-J002, SKP-K003 and SKP-M004, carry settled markers. This index supplies the source for SKP references in the findings. It records provenance without reestimating or rewriting closed work.

| Archive | Assumed ticket and line | Disposition |
|---|---|---|
| `EPIC-A-foundation.yaml` | `SKP-A001:32`, `SKP-A002:58`, `SKP-A003:88`, `SKP-A004:114` | Environment, project loading and registry. See A-18, G-01/G-02 and J-16–J-18. |
| `EPIC-B-pipeline.yaml` | `SKP-B001:34`, `SKP-B002:59`, `SKP-B003:90`, `SKP-B004:121` | Resolve, validate, render and route. See A-14, A-22/A-23 and E-03. |
| `EPIC-C-developer-experience.yaml` | `SKP-C001:35`, `SKP-C002:59`, `SKP-C003:82` | Diff and overwrite UX. Check A-15/A-16 and the recovered legacy items above. |
| `EPIC-D-safety.yaml` | `SKP-D001:33`, `SKP-D002:57`, `SKP-D003:83`, `SKP-D004:103`, `SKP-D005:123`, `SKP-D006:148`, `SKP-D007:172`, `SKP-D008:193`, `SKP-D009:217` | Consent, collision, interruption and diagnostics. See B-04, D-09, G-06/G-07. |
| `EPIC-E-scaffolding.yaml` | `SKP-E001:33`, `SKP-E002:54`, `SKP-E003:74`, `SKP-E004:98` | Scaffold commands. Preserve explicit custom harness creation. See B-03/A-21. |
| `EPIC-F-testing.yaml` | `SKP-F001:37`, `SKP-F002:62`, `SKP-F003:86` | Continue contribution CI and the owner gates. See D-03 through D-05. |
| `EPIC-G-code-quality.yaml` | `SKP-G001:30`, `SKP-G002:50`, `SKP-G003:70`, `SKP-G004:91`, `SKP-G005:112`, `SKP-G006:134`, `SKP-G007:156`, `SKP-G008:177` | The YAML spike retained the maintained parser. Evaluate exceptions on their scope and justification. |
| `EPIC-H-release-readiness.yaml` | `SKP-H001:33`, `SKP-H002:58`, `SKP-H003:78`, `SKP-H004:104`, `SKP-H005:125`, `SKP-H006:147`, `SKP-H007:168`, `SKP-H008:193` | Completions, man page and release checks. See D-06, H-06, I-01 and J-26. |
| `EPIC-I-distribution.yaml` | `SKP-I001:46`, `SKP-I002:222`, `SKP-I003:255`, `SKP-I004:308`, `SKP-I005:355`, `SKP-I006:391`, `SKP-I007:424`, `SKP-I008:454`, `SKP-I009:480`, `SKP-I010:509` | Lifecycle, delivery, prompts and detection. Keep the original deferrals and per-skill save policy. |
| `EPIC-J-init-default-harnesses.yaml` | `SKP-J001:56` | Default and project retry guard shipped. The overlapping-file decision remains. |
| `EPIC-K-config-diagnostics.yaml` | `SKP-K001:78`, `SKP-K002:119` | Diagnostics shipped. The reporter and failure-probe routes remain with Stage 3. |
| `EPIC-L-yaml-safe-rendering.yaml` | `SKP-L001:72`, `SKP-L002:114`, `SKP-L003:169`, `SKP-L004:223`, `SKP-L005:260` | Four marked done. SKP-L005 remains deferred. Preserve OD-01 and the rendering follow-ups. |
| `EPIC-M-published-json-schemas.yaml` | `SKP-M001:73`, `SKP-M002:96`, `SKP-M003:130` | Schemas and scaffold modelines shipped. Preserve OD-02 and H-04. |

### Reviewed controls and exclusions

- The project has no persistent service, money flow, sign-in endpoint or webhook delivery path. The high-consequence mutations here are source creation, live file writes, installation metadata, deletion and publishing. Existing protective controls include typed config errors, scoped resolution, mode-restricted state at `src/state/installed.rs:43-47,390-410` and display redaction at `src/distribution/add.rs:269-272` and `src/distribution/list.rs:83-90`. Keep generated test and diagnostic artifacts free of credentials. No audited template or example was treated as an instruction to this review. The examples intentionally contain downstream agent directions. No attempt to redirect this audit was established.
- All 51 tracked Rust source and integration files start with the specified 13-line Apache header. The launcher, two shell scripts and three local TypeScript helpers do not carry that same notice. Preserve interpreter shebangs, the owner’s header rule and third-party attribution. A first-party source check should use the language’s comment syntax and explain how to remedy an omission. This is a repository convention check and makes no licensing determination.
- The [0.6.0 npm tarball](https://registry.npmjs.org/skillprism/-/skillprism-0.6.0.tgz) includes current checksums. The [0.5.0 npm tarball](https://registry.npmjs.org/skillprism/-/skillprism-0.5.0.tgz) includes its own entry. The 0.6.0 package omits that earlier entry because `.github/workflows/release.yml:149-158` merges the current tag into source history ending at 0.4.0. The example pin at `npm/README.md:56` therefore uses the release fallback on a cold cache. Commit `79a1c59` deliberately adopted warning behavior when no checksum is available. That residual risk remains. Keep it explicit, cover both lookup outcomes in D-05 and do not infer that current release checksums are missing.
- The current implementation preserves a file when an overwrite check explicitly refuses `--yes` for the main path, as exercised in `tests/distribution.rs:889-921`. It also rejects divergent typed outputs before writing a skill and supports sharing identical bytes. These controls constrain the specific findings on assets, skips and mixed directories. No blanket transaction or concurrency mandate follows.
- The release workflow and product documentation name specific supported hosts and a versioned subset of skills CLI behavior. No proposal depends on adopting the newest harness catalog, adding a library target, running a daemon or implementing a marketplace.

## Product and feature direction suggestions

1. **Make preview and ownership the strongest reason to use the installer.** Extend the existing diff, per-file hashes and shared-output handling into one inspectable result. The user can see which files will change, which targets share them, and why an existing copy will survive. Start with B-01/B-02 and A-03/A-05. Use the current state store and `tests/distribution.rs:525-687,949-991` to prove retry and removal. This directly serves the solo author and team lead in `.constitution/prd/actors.md:7-32`.
2. **Give authors one source model from scaffold to install.** The project loader, real examples and versioned schemas already provide the pieces. Connect the same group ancestry, stable names, canonical ids and reference checks across entrypoints, then demonstrate a successful conditional template and a precise invalid one. A-09 through A-12, A-21 through A-23 and J-17/J-18 are the evidence. Keep the validation phases explicit.
3. **Make compatibility claims verifiable at the boundary.** Keep the existing pinned skills CLI subset and format-v1 schemas. Decide the manifest consumer, then prove the chosen format. Pair a local launcher fixture with host-specific release evidence and a concise contributor map. D-02, D-05, D-06 and H-06 justify this direction independently of marketplace or store expansion.

## Handoff to planning

The next step, if the owner requests planning, is **`/interview for Tasks`** in this conversation. Read this report and the exact source records before sequencing work. The owner asked for a deep guide-based audit and independent review. Preserve the readable Markdown convention, existing Cargo gates, scoped local verification and the contribution CI model. Use the finding letter for the category, retain the cited evidence, and route J dispositions to the owning stage as repository evidence. Where an earlier stage already owns the outcome, reuse its route. Do not create duplicate work for the shared design.

Resolve the legacy layout through a separately authorized constitution upgrade before relying on full validator results. Keep OD-01 and OD-02 with the project owner, the architecture and ADR gates for SKP-L005, the compile-only and installer split, and the existing single-writer and synchronous decisions. Prioritize risk of unwanted file changes and false update completion. Preserve the unresolved publication and consumer-format decisions. This audit stops at the report. Planning, implementation, rulings, migrations, commits, external messages and releases remain outside its authorization.
