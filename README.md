<!-- showcase:banner:start -->
<p align="center">
  <img src="docs/images/banner.png" alt="sts2-harness by AI Ascension" width="100%">
</p>
<!-- showcase:banner:end -->

<!-- showcase:nav:start -->
**AI Ascension** · [All repositories](https://github.com/AI-Ascension) · [Docs](docs/) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)
<!-- showcase:nav:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AI-Ascension/.github/main/profile/assets/banner-dark.svg">
  <img alt="AI-Ascension — Inspect how AI requests to a game get fenced, one Rust contract at a time. Bounded runtime host trace confirmed. Deterministic tests: confirmed." src="https://raw.githubusercontent.com/AI-Ascension/.github/main/profile/assets/banner-light.svg" width="100%">
</picture>

# Ascension

Open tooling for controlled game-playing agents, starting with Slay the Spire 2.
Coordinate model decisions through explicit interfaces, inspect structured run
records, and replay recorded actions with their original evidence boundaries.

The repository slug remains [`sts2-harness`](https://github.com/AI-Ascension/sts2-harness)
until an approved GitHub rename window. **The Climb — by AI Ascension** is the
series that uses this toolkit to present recorded runs and their evidence.

Watch AI play. Inspect the run. Help it climb.

## Try an offline record workflow

Prerequisites: Git, `rustup`, and the pinned Rust **1.97.1** toolchain. Fetching
the source and locked dependencies requires network access. The following
workflow uses deterministic fakes and needs no game installation, model key,
server, or save.

```sh
git clone --branch main --single-branch https://github.com/AI-Ascension/sts2-harness.git
cd sts2-harness
git checkout cb17b6c15262ce9356f1e85fd475af997aedc445
cargo fetch --locked
cargo run --locked --offline --package sts2-harness --bin sts2-harness-runtime-v2-fake
```

Verified on Linux on 2026-09-07 at that exact commit: exit 0, one fake mutation,
schema bytes verified, duplicate replay without a second application, stale
epoch rejection, and no blind retry after disconnect. This exercises the
record/reconciliation contract. It does not prove a live game or provider run.
For parallel checkouts, give each a separate `CARGO_TARGET_DIR`.

The [Windows campaign](docs/evidence/seeded-astra-campaign-20260906.md) and
[Linux campaign](docs/evidence/linux-seeded-campaign-20260906.md) are separate,
dated source-owner reports. Both reached Defeat; a model-played Victory remains
unverified. Architecture, compatibility, examples, validation, contribution,
and licensing details follow below.

> **AI-Ascension · flagship · tier 4: experiment coordinator** — Experiment coordinator for AI runs: episodes, a pluggable model-provider interface, replay of recorded records, and artifact lineage.
>
> **Status:** deterministic tests, the bounded `runtime-v1` host trace, native runtime-v3 Windows/Linux campaign and fresh-replay evidence, and the additive `seeded-run-v1` source/component transport are `confirmed` for the recorded STS2 v0.107.1 fixtures · model-played Victory, live seeded-run settlement, complete campaign coverage, and broader compatibility `unverified`.
> **Proof:** [45-second browser replay](https://ai-ascension.github.io/proof.html) · [Evidence ledger](https://ai-ascension.github.io/evidence.html) · [This repository on the map](https://ai-ascension.github.io/repositories.html#sts2-harness)
> **Start here:** the harness is the flagship entry point for the organization; the public proof currently lives in [sts2-gateway](https://github.com/AI-Ascension/sts2-gateway) because that is where the first fenced boundary is tested.
> **Owner:** The harness maintainers own the experiment control plane and its records: coordination, provider ports, runs and episodes, trajectories, replay, and artifact lineage.
> **Contribute:** [Organization guide](https://github.com/AI-Ascension/.github/blob/main/CONTRIBUTING.md) · [First tasks](https://ai-ascension.github.io/contributing.html)
>
> AI-Ascension is an independent project. It is not affiliated with or endorsed by Mega Crit or Valve and grants no rights to game files, assets, or marks.

Status: Wave 2 codebase initialization plus a bounded runtime coordinator. The target-owned harness
package contains pure coordinator ports and deterministic fake-boundary tests; an authorized
`runtime-v1` trace confirms the coordinator-to-host path for one exact disposable STS2 profile.
Dated runtime-v3 evidence additionally confirms visible Astra-controlled Windows and Linux
setup-to-Defeat campaigns and fresh-process replays through harness, MCP, gateway, and mod. This
target also contains the additive seeded-run-v1 startup handoff: a bounded, context-digest-bound
plan and one durable reservation before the single start mutation. Its source/component checks do
not establish native seeded-run settlement, profile/save isolation, or release compatibility. This
target is distinct from any legacy or reference checkout and contains no game files, model weights,
datasets, provider credentials, or generated product artifacts.

The current research baseline is the self-contained
[`STS2 Expert-State Information Architecture`](docs/research/STS2_EXPERT_STATE_INFORMATION_ARCHITECTURE_2026-09-03.md).
It is a proposed harness-facing research specification: it separates fair-play observation from
privileged data, records the initial 144-state inventory as requiring target-build validation, and
does not turn the bounded campaign evidence into complete state-discovery or coverage evidence.

The companion [`generated expert-state package`](docs/research/sts2-expert-state-package/README.md)
contains the 131-state requirements baseline, typed inventories, JSON schemas, synthetic fixtures,
per-state Markdown requirements, and Mermaid source diagrams. It is generated research material,
not a game adapter or target-build certification.

## Phase 2 context-control seam

The companion now exposes `context_control` beside the existing provider ports. Its renderer has a
legacy profile that preserves existing input bytes and an enabled profile that emits bounded,
attributed managed context with a pinned adapter revision. Immutable prepared bytes can be sent
through `ExoSession::decide_prepared`; the Ollama bridge uses the same managed-context projection
while preserving its legacy body when the profile is absent. `ControlAuthority` keeps pause,
commit, resume, stop, idempotent receipts, plan fencing, and a bounded recovery journal. The module
never owns game state or direct game actions. Contract artifacts and the cross-repository source
pin are in `contracts/context-control`.

## Phase 3 context-memory seam

The additive `context-memory.v1` contracts are pinned in [`contracts/context-memory`](contracts/context-memory).
This harness module owns the bounded memory policy: source admission and provenance, causal and
revocation fences, deterministic lexical retrieval, exact extracts, explicit fake summary jobs,
independent review/admission, whole-input selection, approval binding and map/telemetry records.
Content remains private to the module; wire metadata is closed and digest-bound. The target console
consumes this policy through its permissioned facade and does not create a second corpus or scheduler.

Memory is disabled by default at the target boundary. The fake summary peer records bounded source
identities and bytes for offline tests only; it has no game, management, shell, or arbitrary-network
capability. Selection and admission never resume a run, and commit-held approvals require the
existing explicit Phase 2 resume. Revocation denies dependent entries before cleanup. See
[`docs/MEMORY.md`](docs/MEMORY.md) and [`docs/decisions/0014-context-memory-phase3.md`](docs/decisions/0014-context-memory-phase3.md).

## Owner and consumers

The target owner is the harness maintainers. The harness owns the experiment control plane and the
records produced by it: multi-instance coordination, model/provider ports, runs and episodes,
observations and actions, trajectories, deterministic replay, scoring/evaluation, dataset preparation,
and artifact lineage.

It consumes the MCP server and gateway through declared interfaces. The MCP server is the thin adapter
for its protocol; the gateway is the lifecycle/routing control plane. Provider implementations enter
through an explicit provider port. Operators, replay tools, evaluators, training jobs, and artifact
stores consume harness-owned records through versioned interfaces. Runtime communication is not a
permission to import another repository's implementation crate.

## Boundary and non-goals

The harness has no direct game access. It does not load host assemblies, call game objects, own game
rules or legal actions, launch or route game processes, manage leases, implement MCP framing, or
replace gateway authority. The game mod/host remains authoritative for state and mutation at the host
boundary. Core coordination policy must remain free of transports, hosts, processes, and concrete
providers.

Wave 2 adds one non-empty target-owned Rust package at `crates/harness`. It owns run and episode
identity, route requests, provider-neutral model execution, append-only record seams, deterministic
replay evaluation, artifact metadata/lineage, and bounded shutdown orchestration. Its tests use only
deterministic in-memory fakes. It does not add a provider call, game launch, gateway lease manager,
MCP framing, game rule, scorer, dataset exporter, or training integration.

## Runtime topology

```text
model/provider -- declared provider port --> harness
harness -- MCP client --> MCP server -- control/interaction --> gateway
gateway -- owned allocation/lease/routing --> isolated game-mod instances --> game host
harness -- versioned records/artifacts --> approved artifact store or offline consumer
```

The arrows are runtime contracts only. The compile-time graph is adapter and port based; it must not
depend on game-host or game-mod implementation code. The harness cannot bypass MCP or gateway to
contact a game process.

## Contract and protocol scope

`sts2-protocol` is accepted as the sixth implementation target. It owns only genuinely shared,
language- and transport-neutral contract artifacts: namespace-qualified correlation/lineage metadata,
independent version/profile descriptors, selected lifecycle/deadline/error envelope metadata, schema
manifests, and implementation-neutral conformance vectors. It is not a runtime service and does not
own game semantics, HTTP/MCP framing, gateway leases, provider behavior, storage, or a generic
`common` implementation crate.

Named prospective consumers are `sts2-game-core`, `sts2-gateway`, `sts2-mcp-server`, and
`sts2-harness`; each consumes only the protocol profiles mapped to its boundary. `sts2-game-mod`
remains authoritative for host access and mutation and is not a current protocol consumer unless a
later decision accepts a specific neutral artifact. Protocol releases, schema/profile versions, and
consumer versions remain independent. Consumers record the protocol revision/profile and schema
digest in compatibility and artifact lineage records. The accepted decision, including conformance
requirements, is recorded in
[`docs/decisions/0002-sixth-target-protocol-decision.md`](docs/decisions/0002-sixth-target-protocol-decision.md).

The minimal deterministic POC consumes the copied release-like artifact at
`protocol-artifact/poc-v1/`, whose manifest records `sts2-protocol/poc-v1`, the source schema,
generator, and schema digest. Its fake vertical slice is exactly:
`harness -> MCP -> gateway -> game-mod -> game-core`. The runner emits one canonical trace event
per boundary for a state read, an accepted `use_budget` action, and a rejected zero-unit action.
This is offline source/test evidence only; it does not establish live transport, process, host,
game, provider, or compatibility behavior. See [`MINIMAL_POC_REPORT.md`](MINIMAL_POC_REPORT.md).

Harness-owned contracts keep these namespaces distinct: `instance_id`, `session_id`, `run_id`,
`episode_id`, `trajectory_id`, `request_id`, `action_id`, `trace_id`, `model_execution_id`, and
`artifact_id`. Records bind only the independent versions that affect them, including harness,
trajectory/schema, scoring, training/dataset, provider profile, MCP, gateway, and game/mod versions.
An acknowledgement, model response, accepted action, or trajectory does not by itself prove effect,
semantic correctness, reproducibility, or runtime compatibility.

## Evidence and provenance

Claims use `confirmed`, `source-derived`, `inferred`, `proposed`, `unverified`, or `unsupported`.
This target has source/documentation evidence, deterministic offline fake-test evidence, a dated
component trace against a synthetic downstream, a dated exact-host runtime trace, and native
runtime-v3 campaign/replay evidence. Astra provider execution, gameplay-rule mutation, and replay
fidelity are confirmed only for the recorded Windows/Linux v0.107.1 fixtures; model-played Victory,
complete state/branch coverage, scoring validity, training outcomes, and compatibility beyond the
recorded host remain unverified. See the [Windows campaign and replay](docs/evidence/seeded-astra-campaign-20260906.md)
and [Linux campaign and replay](docs/evidence/linux-seeded-campaign-20260906.md) records.

Imported or generated records must carry origin, license, generator, input identity, and digest. Do not
copy or transliterate reference implementation source. Do not retain credentials, private prompts or
model output, valued saves, personal paths, proprietary host bytes, or unsanitized multiplayer/game
text.

## Layout and local validation

Responsibility directories are `crates/harness`, `experiments`, `schemas`, `conformance`, `docs`,
`tests`, and `tools`. The repository foundation and its rules are described in
[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md), [`docs/PRODUCT.md`](docs/PRODUCT.md), and
[`docs/REPOSITORY_LAYOUT.md`](docs/REPOSITORY_LAYOUT.md). The staged planning prompt remains an input
for future specification work; it is not implementation evidence.

The local read-only validation entrypoint is:

```bash
cargo run --locked --package repo-policy -- --strict
cargo metadata --locked --no-deps --format-version 1
(cd protocol-artifact/seeded-run-v1 && sha256sum -c SHA256SUMS)
```

For Rust changes, also run `cargo fmt --all --check`,
`cargo clippy --workspace --all-targets --all-features --locked -- -D warnings`, and
`cargo test --workspace --all-targets --all-features --locked`. Missing runtime dependencies are
reported as unverified rather than converted into a pass.

## Runtime slice coordinator

For user-selected Ollama models, see [Ollama model selection](docs/OLLAMA_MODEL_SELECTION.md).

The current management HTTP commands, `sts2-workflow serve` and
`sts2-harness-runtime serve-workflow`, require Linux with accessible procfs and pidfd support.
They refuse inherited ignored `SIGCHLD` before spawning because cleanup requires waitable
child exit statuses; launch them with default child-wait semantics.
They start an owned backend process so a stalled handler can be terminated and reaped before
replacement. On Windows and other platforms these two commands return
`owned_management_platform`; they no longer start the earlier in-process server. Other runtime
commands and the historical Windows campaign records have their own compatibility scope.
Dispatch defaults to 30 seconds, independently of the five-second read and write budgets.
Backend retirement can leave an external write uncertain and invalidates every in-memory live
session in that backend; recover the original operation identity before taking another action.
See [ADR 0091](docs/decisions/0091-owned-management-backend-termination.md) for configuration,
diagnostic-loss reporting, recovery and the generic embedding API's different shutdown contract.

The standalone `sts2-harness-runtime` binary is the explicit coordinator for the first
`runtime-v1` trace. It allocates one configured gateway lease, starts the MCP process, performs
initialize/list/state/action/stale-action/fresh-state calls, checks the effect witness and stable
rejection, closes MCP stdin, and releases the lease. It has no direct game or mod access.

The process uses configured bearer tokens and separate instance, gateway session, MCP session, lease,
and epoch identities. Runtime-v2 process records additionally emit a bounded
`lineage` object containing `run_id`, `episode_id`, `trajectory_id`, and `artifact_id`, plus the
MCP request-ID sequence and downstream correlation IDs for each observed response. Callers may
override the redacted record identities with `STS2_RUN_ID`, `STS2_EPISODE_ID`,
`STS2_TRAJECTORY_ID`, and `STS2_ARTIFACT_ID`; the harness rejects empty, unsafe, oversized, or
colliding lineage values. The synthetic component run and the authorized exact-host run are
recorded separately. The latter confirms the managed host callback and bounded STS2 effect for the
safe probe. The separate runtime-v3 records confirm settled gameplay actions and fresh replay
correspondence for the named fixtures; they do not establish broader compatibility.

The same binary has an opt-in `runtime-v3-gameplay` profile. Set `STS2_RUNTIME_PROFILE` to that
value and provide the exact reviewed `STS2_EXO_REVISION`, direct `STS2_EXO_BRIDGE_BINARY`, and
`STS2_OBJECTIVE` inputs. The profile requires the six semantic MCP tools, keeps host payloads at the
MCP boundary, and fails closed when the gateway, MCP process, Exo bridge, or target runtime is
missing. The host `visible_seed` is preserved by default for repeatable invocation and replay.
The profile also admits the Exo deployment through `STS2_EXO_ADMISSION`
([ADR 0031](docs/decisions/0031-runtime-exo-admission-gate.md),
[ADR 0032](docs/decisions/0032-inspected-admission-identity.md)): the default reviewed `envelope`
mode inspects the bytes of the bridge executable it is about to launch and the package artifact at
the required `STS2_EXO_PACKAGE_PATH`, and refuses the run before any model call while a capability,
digest, revision, route or schema is not admitted or while a pinned identity axis has no inspected
artifact to bind to; a raw-wire development bridge requires the explicit `legacy` acknowledgement.
Set `STS2_EXO_FORWARD_VISIBLE_SEED=false` for an explicitly seed-blind experiment
(only `true`/`false` are accepted). Configure
`STS2_SESSION_ID=session-1` and `STS2_MCP_SESSION_ID=mcp-session-1` explicitly in both the gateway
and harness environments; use the same `STS2_RUNTIME_PROFILE=runtime-v3-gameplay`
for both processes. Gateway and MCP session identities remain separate namespaces. The harness
passes both identities and the profile to its MCP child. Harness, gateway, and MCP default to the
independent MCP session `mcp-session-1`; a shared explicit override also keeps custom session names
consistent across processes. The native watchdog worker adapter is documented in
[`docs/worker-endpoint-v1.md`](docs/worker-endpoint-v1.md). It is a Linux-only, owner-local
authenticated endpoint around the harness worker runtime; its bootstrap, peer-image proof,
credential prelude, bounded framing, durable admission, and child resume behavior remain distinct
from gameplay settlement and live-host evidence.
The current runtime-v3 handoff has been exercised on the named Windows and Linux v0.107.1 fixtures.
The Windows campaign reached Defeat without a controller restart; the Linux campaign reached
Defeat after one controller restart following a catalog-read failure. Both had fresh-process
replays with zero provider calls and no unresolved operations. Model-played Victory, other seeds,
all characters/branches, and native multiplayer remain unverified.

For a fresh seeded campaign replay, set `STS2_REPLAY_TRAJECTORY` to the recorded JSONL file and
leave `STS2_COMBAT_DEMO` false. The episode path validates a complete setup-to-victory/defeat
source, checks current observations and exact legal action payloads, and emits replay provenance
without constructing a provider transport. Existing runtime configuration validation still applies.
An initial rejected admission with no effect and the same seed is counted in provenance and
omitted from dispatch, even if public state advanced asynchronously. An unresolved mutation is
never skipped. Bounded waits may await an exact recorded boundary before the next replay action.
`STS2_REPLAY_PREFIX=true` explicitly permits a source ending at a settled actionable checkpoint;
successful checkpoint verification releases the runner lease and does not report episode completion.
The default remains complete replay. See [the replay decision](docs/decisions/0009-seeded-episode-replay.md)
for comparison rules and evidence limits.

A replay source with a `seeded_run_receipt` preamble is admitted only when its complete MCP receipt
chain and the current seed plan, ordinal, mode, requested seed, selected context, context digest,
profile, and game/mod compatibility agree exactly. The receipt must prove the original fence,
advanced map observation, canonical seed, and `run_started` witness before replay can allocate its
runner path; malformed wrappers and non-settled error results fail closed. This is local
source/component replay admission, not proof that a seed replay or provider call ran.

## Seeded-run transport handoff

When `STS2_SEED_PLAN_JSON` is set, `sts2-harness-runtime` validates one bounded plan entry and a
concrete selected context before it starts an MCP process. The context is standard Ironclad with
ascension 0 through 20, ordered acts and modifiers, a profile baseline, save policy, and game/mod
compatibility identities. `STS2_SEED_PLAN_DIGEST` and `STS2_SEED_CONTEXT_DIGEST` may pin the
canonical SHA-256 values; `STS2_SEED_ENTRY_ORDINAL` selects a contiguous plan entry, while
`STS2_SEED_OPERATION_ID`, `STS2_SEED_RUN_MODE`, and `STS2_SEED_CONTEXT_JSON` identify the request.
The optional `STS2_SEED_VERIFY_IDEMPOTENCY=true` performs an exact duplicate check after settlement.

The runner first observes the allocated host to establish the generation fence, then atomically
writes `STS2_SEED_RESERVATION_PATH`. A new reservation allows exactly one `start_seeded_run` call
through the `seeded-run-v1` MCP profile. A matching `start_pending`, `unknown`, or `settled`
reservation enters reconcile-only recovery; timeout or disconnect keeps the same operation ID and
never retries the seed mutation. Settlement requires the canonical seed, a fresh advanced host
observation, and the `run_started` effect witness. The copied artifact is schema digest
`5c659f344be78f84e8d783986925d462714f933cac95d18943358992f7d3e2b8`, aligned with protocol main
`d3ab5fca7d9d74bb31eeb3e5b343d8024ee44404`. These checks are source/component and artifact
evidence; they do not establish a native run, profile/save isolation, gameplay, deployment, or
release support.

## Native co-op consumer boundary

The harness now consumes the accepted `sts2-protocol/coop-native-v1` component artifact. The
transport-free consumer validates its closed envelope, provenance and schema digest, strict
request/response direction (including bodyful same-operation recovery requests), opaque peer-token
uniqueness, host-generation fences, legal-catalog identity, effect/receipt generation relations,
and recovery state transitions. Its coordinator records requested, accepted, settled, rejected,
unknown, duplicate and reconciled outcomes and never blindly retries an unknown mutation.

This is source and deterministic component evidence only. The consumer has no MCP process, HTTP
client, gateway lease, provider, game access, or live native session. The accepted component artifact
and its seventeen goldens do not prove native peer admission, host legality, settled shared effects,
checksum convergence, disconnect/rejoin behavior, deployment, or release compatibility; those remain
`unverified` until an authorized disposable two-peer host run records each witness.

## Runtime-v2 deterministic fake lane

The separate `sts2-harness-runtime-v2-fake` binary consumes the copied `runtime-v2` release-like
artifact, verifies its source/package bytes and checksums, and runs one in-memory instance through
`requested -> accepted -> unknown -> reconciled -> settled`, a fresh generation `N+1` observation,
duplicate replay without a second mutation, and stale-epoch rejection. It does not change the
Runtime-v1 coordinator or contact a live host, game, provider, model, profile, save, or network.
Live host settlement, gameplay mutation, provider/model execution, and Runtime-v2 compatibility
remain `unverified`; see
[`docs/evidence/runtime-v2-fake-20260902.md`](docs/evidence/runtime-v2-fake-20260902.md).

## Runtime-v4 expert coordinator boundary

At current harness main
[`3926e5a30ab569612e67d2dfdc6542f1391e95d7`](https://github.com/AI-Ascension/sts2-harness/commit/3926e5a30ab569612e67d2dfdc6542f1391e95d7),
the coordinator consumes the copied `runtime-v4-expert` state and `runtime-v4-expert-action`
artifacts, validates the fair-play observation and host-generated legal-action catalog, and runs
bounded executable composition and recovery checks through the expert MCP profile. Their schema
digests are `0ee034d5da83f34e9fa0ba23038738d56ef8cfccb1c6e752af3ab63d212c8e42` and
`393318bda8c3522c0ecbacc78b95471a9f4dc3f825169d2048f4c74a7b7f2929`, aligned with the protocol
artifact admitted from protocol main `f2dac90529f584a6511c1760adce9da28f7f910a`; current protocol
main is `d3ab5fca7d9d74bb31eeb3e5b343d8024ee44404`. The separate REST-action artifact remains a candidate
at digest `bb3555fae28eb1f79d08a15e9884696a579e4c20836f5016509f17e0f4c36fbd`. These are
source/component and bounded synthetic composition checks; the harness has no direct host access,
so native host legality, settled effects, provider-run compatibility, deployment, release, and live
end-to-end behavior remain unverified.

## License

<!-- showcase:license -->
<!-- showcase:license:sha256=1e1da3e1b8f3b1434745e8bb2b65c4b9646d9e9805dee9275d59268bfda85bc4 -->
<!-- showcase:license:body:start -->
Code and documentation are licensed under the MIT License; see `LICENSE`.
<!-- showcase:license:body:end -->

<!-- showcase:credit:start -->
<!-- generated-by: github-showcase-skill v=1.0.0 std=ct-std-v1 -->
<p align="center"><sub>README styled with <a href="https://github.com/CompleteTech-Skills/github-showcase-skill">github-showcase-skill</a> by CompleteTech LLC · <a href="https://github.com/CompleteTech-Skills/github-showcase-skill#quick-start">Get the skill</a></sub></p>
<!-- showcase:credit:end -->

<!-- showcase:footer:start -->
<p align="center">
  <a href="https://www.complete.tech">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo-dark.png">
      <img src="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo.png" alt="CompleteTech LLC" width="200">
    </picture>
  </a>
  <br>
  Built by <a href="https://www.complete.tech">CompleteTech LLC</a> · Innovation at Every Integration
</p>
<!-- showcase:footer:end -->
