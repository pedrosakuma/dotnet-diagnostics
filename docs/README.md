# Documentation

> **v0.27.0 — HTTP destination attribution and trustworthy networking evidence** ([CHANGELOG](../CHANGELOG.md#0270--2026-09-18))
>
> - **Opt-in HTTP destination attribution without target changes** — use
>   `includeHttpDestination=true` (MCP) or `--include-http-destination` (CLI).
>   Structured, redacted scheme/host/port evidence is separate from native tags;
>   see [HTTP Activity tags](./http-activity-tags.md) for scope and privacy limits.
> - **Networking latency includes accepted failed completions.** Version-2
>   population/outcome counts make that change explicit; review the
>   [migration notes](../CHANGELOG.md#0270--2026-09-18) before comparing captures.
> - **Unavailable is not zero.** Per-metric availability, accepted/retained sample
>   counts, correlation accounting and acquisition quality survive focused queries.
>   Early exits and parser failures no longer imply a fully observed window.
> - **Concurrent HTTP attribution is conservative and bounded.** Ambiguous
>   identities and missing evidence remain explicit rather than guessed.
> - Still current: non-loopback cleartext HTTP is refused by default (see
>   [`client-setup.md` → Transport security](./client-setup.md#transport-security-non-loopback)),
>   high-risk operations pause for explicit acknowledgement — CLI callers pass
>   `--acknowledge-risk high|critical` (see
>   [`authorization.md` → per-call confirmation](./authorization.md#per-call-confirmation) and
>   [`cli-reference.md` → Risk preflight](./cli-reference.md#safety-preflight)) — and the canonical
>   operation matrix lives in [`production-safety.md`](./production-safety.md).

## New user onboarding path

1. **Install and bind to loopback** for initial evaluation:
   [`consumer-install.md` → § 1](./consumer-install.md#1-pick-a-distribution)
2. **Run a first low-risk diagnostic** (`inspect_process(view="list")` — no acknowledgement
   required) to confirm connectivity:
   [`consumer-install.md` → § 4](./consumer-install.md#4-first-diagnostic-and-safety-orientation)
3. **Read the safety model** before collecting traces or dumps — operations are classified
   low / moderate / high / critical and high/critical require deliberate approval:
   [`production-safety.md`](./production-safety.md)
4. **Make the production go/no-go decision** with explicit topology, transport, identity,
   approval, evidence, smoke, and rollback pass conditions:
   [`production-readiness checklist`](./production-safety.md#production-readiness-checklist)
5. **Plan evidence retention and disposal** before the first capture — diagnostic data can
   contain PII, credentials, and business-sensitive content:
   [`production-safety.md` → Retention, access, and disposal](./production-safety.md#retention-access-and-disposal)

---

The repo ships **three NuGet deliverables** on one shared Core capture engine, plus a VS Code
extension for interactive live counters. Start with the track you're using, then reach for the
cross-cutting references.

> **Instrumentation boundary.** Standard EventPipe and ClrMD diagnostics require no target
> code changes or prior instrumentation. MCP-only
> `collect_sample(kind="method-params")` is deliberately different: it is an explicit,
> privileged, security-gated dynamic attach of vendored dotnet-monitor profilers plus a startup hook,
> temporarily instrumenting only the caller's allowlisted methods.

### Cross-cutting

| File | What it covers |
|---|---|
| [`production-safety.md`](./production-safety.md) | Production-readiness go/no-go checklist, canonical generated operation/discriminator/modifier safety matrix, production profiles, EventPipe exposure boundary, and evidence retention/access/disposal expectations |
| [`output-examples.md`](./output-examples.md) | **What each capture actually returns** — real, trimmed output per family (counters, gc, exceptions, threadpool, contention, cpu, allocation), stamped per release |
| [`investigation-playbooks.md`](./investigation-playbooks.md) | Step-by-step recipes for common symptoms (slow, leaking, 5xx, slow HTTP, NativeAOT) |
| [`bad-code-scenarios.md`](./bad-code-scenarios.md) | The anti-patterns in `samples/BadCodeSample/` and the investigation flow each one exercises |
| [`blinded-agent-evaluation-harness.md`](./blinded-agent-evaluation-harness.md) | Advisory symptom-driven model harness: blinding boundary, approved diagnostic tools, budgets, provenance, real-smoke configuration, and artifact retention |
| [`advisory-agent-calibration.md`](./advisory-agent-calibration.md) | Draft #921 human-review packet workflow, semantic rubric, honest denominators, and proposed development/heldout pilot matrix |
| [`prospective-counter-evidence-contract.md`](./prospective-counter-evidence-contract.md) | Explicit opt-in counter evidence v2 projection and prospective magnitude/abnormality/causality and capability-aware recommendation guidance |
| [`case-studies/`](./case-studies/) | **Narrated end-to-end investigations** — each tells the story of one non-obvious failure from misleading symptom → refuted wrong hypothesis → real cause → fix → verification, with the real captures at every step |
| [`resource-boundedness.md`](./resource-boundedness.md) | Per-collector memory/retention caps for long or high-volume captures — what's bounded, the eviction strategy, and how a cap hit is surfaced in `notes[]` |
| [`real-operating-envelope-acceptance.md`](./real-operating-envelope-acceptance.md) | Opt-in #1041 live CoreClrSample workload matrix, matched ephemeral/durable scheduling, immutable evidence and interpretation limits; live execution is not part of ordinary CI |
| [`runtime-version-compat-matrix.md`](./runtime-version-compat-matrix.md) | Which **target-process** .NET runtimes (6/7/8/9/10) are officially supported vs. CI-validated vs. untested, and the `CrossVersionTargetTests` suite backing it |
| [`hotpaths/`](./hotpaths/README.md) | CPU/allocation profiling of each collector's *own* code (companion to `resource-boundedness.md`, which bounds memory rather than CPU) |
| [`ci-nuget-cache.md`](./ci-nuget-cache.md) | A/B measurement of NuGet cache policy on hosted CI runners (`ci.yml`/`kind-integration.yml`) and the resulting `setup-dotnet` built-in cache decision |
| [`ci-selection-observer.md`](./ci-selection-observer.md) | Observation-only CI change-risk classifier: hypothetical suite recommendations, SHAs, actual results and caveated savings estimates (no skipping) |
| [`design/`](./design/) | Feature designs and RFCs covering evidence, security, UX and capability-gate tradeoffs; each document declares its implementation status |
| [`design/statistical-evidence-contract.md`](./design/statistical-evidence-contract.md) | #1308 scenario-first statistical evidence vocabulary, method registry, independence/compatibility rules, old-artifact behavior, surface ownership, and measured schema/payload cost; no shared DTO or verdict engine approved |
| [`research/cpu-hotspot-movement-variability.md`](./research/cpu-hotspot-movement-variability.md) | #1313 repeated capture-level CPU hotspot evidence — GO for compatible paired share/rank movement with explicit symbol-quality and backend abstention; no CPU-time or performance verdict |
| [`research/threadpool-sustained-backlog-evidence.md`](./research/threadpool-sustained-backlog-evidence.md) | #1312 bounded-window ThreadPool scenario evidence — GO for scenario-defined persistence, duration, robust slope and independent queue/worker movement; no starvation verdict or universal threshold |
| [`design/durable-capture-rfc.md`](./design/durable-capture-rfc.md) | Discussion draft: local durable capture packages, bounded acquisition, replay limits and storage alternatives; no shipping API changes |
| [`design/durable-capture-contract.md`](./design/durable-capture-contract.md) | Reviewed DC1 contract for an internal one-artifact lifecycle spike; identity/versioning, immutable publication/recovery and budgets; public API placement remains proposed |
| [`research/`](./research/README.md) | Point-in-time spikes and prototypes (feasibility studies, protocol migration assessments, tool-budget measurements) — read the linked issue for current status, since a spike's verdict can be superseded later |
| [`research/request-latency-distribution-shift.md`](./research/request-latency-distribution-shift.md) | #1306 bounded live/replay evidence for request-latency distribution shifts; GO for a separate minimal product contract without a regression/improvement verdict |
| [`research/bounded-multi-evidence-investigation-context.md`](./research/bounded-multi-evidence-investigation-context.md) | #1265 spike: current CLI/extension ownership and replacement inventory, bounded hybrid contract, minimum non-causal correlation scenario, and conditional GO decomposition |

### MCP server (`dotnet-diagnostics-mcp`)

| File | What it covers |
|---|---|
| [`tool-reference.md`](./tool-reference.md) | Every MCP tool: parameters, returns, runtime requirements, examples |
| [`authorization.md`](./authorization.md) | **Bearer scopes** — which scope each tool needs, default policy per transport, token config, and the `confirm=true` gate |
| [`aot-coverage.md`](./aot-coverage.md) | NativeAOT capability matrix and limitations |
| [`consumer-install.md`](./consumer-install.md) | Full install walkthrough (global tool, container, self-contained binary, Linux ptrace) |
| [`client-setup.md`](./client-setup.md) | Connecting to the server from the C# SDK, GUI MCP clients, and `curl` smoke tests |
| [`local-docker-sidecar.md`](./local-docker-sidecar.md) | Reproducing the K8s sidecar topology locally with an anchored Docker PID namespace + shared `/tmp` |
| [`external-investigation-docker.md`](./external-investigation-docker.md) | Kubernetes-style `attach_to_pod`/proxy passthrough for a **Docker** sidecar — a central orchestrator MCP forwards diagnostic calls to an operator-configured external MCP profile, so the client never sees the sidecar's URL or bearer token |
| [`perf-compat-matrix.md`](./perf-compat-matrix.md) | Linux `perf` compatibility matrix for the CPU/off-CPU/native-alloc/native-lock-contention collectors — supported environments, the non-privileged unit coverage, the opt-in live smoke workflow, and the structured perf failure-mode reference |
| [`central-orchestrator-design.md`](./central-orchestrator-design.md) | The central-orchestrator topology (`list_orchestrator`/`attach_to_pod`/`detach_from_pod`) — namespace/workload/pod discovery, ephemeral-container attach, and cross-MCP handoff options |
| [`cross-mcp-byte-fetch-runbook.md`](./cross-mcp-byte-fetch-runbook.md) | Worked example of the `get_bytes` cross-MCP handoff path when sibling MCPs (`dotnet-assembly-mcp`, `dotnet-native-mcp`) can't see the pod-local filesystem and twin sidecars aren't feasible |
| [`handoff-contract.md`](./handoff-contract.md) | The `MethodIdentity` handoff contract between `dotnet-diagnostics-mcp` and the companion `dotnet-assembly-mcp` |
| [`windows-sidecar-service.md`](./windows-sidecar-service.md) | Running the MCP server as a privileged Windows service sidecar (companion to `consumer-install.md`'s dev-workstation Scheduled-Task path) — needed for off-CPU sampling and other elevated captures |
| [`manual-mcp-smoke-test.md`](./manual-mcp-smoke-test.md) | Manual real-client smoke checklist run before cutting a release or after a change touching transport, auth, or protocol negotiation |

### CLI (`dotnet-diagnostics-cli`)

| File | What it covers |
|---|---|
| [`cli-reference.md`](./cli-reference.md) | **Standalone `dotnet-diagnostics-cli`** — install, every command + flags, and the stateful `session` REPL (the human/script counterpart to the MCP server) |

### VS Code extension

| File | What it covers |
|---|---|
| [`../vscode-extension/README.md`](../vscode-extension/README.md) | Install prerequisites, configure the CLI executable, and use the live runtime-counters panel |

### BenchmarkDotNet diagnoser

| File | What it covers |
|---|---|
| [`../src/DotnetDiagnostics.BenchmarkDotNet/README.md`](../src/DotnetDiagnostics.BenchmarkDotNet/README.md) | The in-process `[DiagnosticKind]` diagnoser — attach Core captures to a `[Benchmark]` |

### Deployment

| Platform | Guide |
|---|---|
| Kubernetes sidecar | [`../deploy/k8s/README.md`](../deploy/k8s/README.md) |
| Helm chart | [`../deploy/helm/README.md`](../deploy/helm/README.md) |
| Azure | [`../deploy/azure/README.md`](../deploy/azure/README.md) |
| AWS | [`../deploy/aws/README.md`](../deploy/aws/README.md) |
| GCP | [`../deploy/gcp/README.md`](../deploy/gcp/README.md) |
