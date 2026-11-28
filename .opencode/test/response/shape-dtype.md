# Shape/Dtype Agent Audit — `/home/talha/Desktop/debugger/.opencode/agents/shape-dtype.md`

## Scope inventory

**Audited file (1):**
- `/home/talha/Desktop/debugger/.opencode/agents/shape-dtype.md`

**Context/reference files read (not formally audited; spot-checked for cross-file consistency):**
- `/home/talha/Desktop/debugger/.opencode/agents/data-pipeline.md`
- `/home/talha/Desktop/debugger/.opencode/agents/training-instability.md`
- `/home/talha/Desktop/debugger/.opencode/agents/agent-reviewer.md`
- `/home/talha/Desktop/debugger/AGENTS.md`
- `/home/talha/Desktop/debugger/.opencode/skills/deploy-troubleshoot/SKILL.md`
- `/home/talha/Desktop/debugger/.opencode/skills/env-conflict/SKILL.md`
- `/home/talha/Desktop/debugger/.opencode/skills/numpy-serialization/SKILL.md`

**Repository inventory vs. this invocation:** the repository contains four agent files and three skill files. This invocation's audit target is the single `shape-dtype` subagent; the other files are read as context and spot-checked, but are not assigned pass/fail status here. All referenced agents exist. `shape-dtype` references no skills, so there are no broken skill links from the target.

**Inventory note:** the glob tool did not traverse the hidden `.opencode/` directory; directory reads were used instead. All in-scope files were found and read.

---

## 1. Summary table

| File | Status | Critical | Major | Minor | Stylistic/Nitpick |
|---|---|---:|---:|---:|---:|
| `/home/talha/Desktop/debugger/.opencode/agents/shape-dtype.md` | **Needs Fix** | 0 | 2 | 8 | 3 |

Status rationale: frontmatter is valid and the agent is usable for PyTorch, but there are two Major issues (TF/Keras support is claimed while dynamic tracing is PyTorch-hook-only; blanket `bash: ask` is a least-privilege/safety gap and the “pre-approved read-only” wording is contradicted by the unsandboxed-Python warning). No Critical issue.

---

## 2. Per-file detail

### `/home/talha/Desktop/debugger/.opencode/agents/shape-dtype.md`

**Status:** Needs Fix — 0 Critical, 2 Major, 8 Minor, 3 Stylistic/Nitpick.

| ID | Severity | Issue | Suggested fix |
|---|---|---|---|
| T1 | **Major** | **TF/Keras support is claimed, but dynamic tracing is PyTorch-specific.** Inputs line 33 lists “PyTorch `nn.Module`, TF/Keras model, or equivalent”; Tracing Modes line 109 says “Register forward hooks on every module,” which is a PyTorch mechanism. There is no Keras callback, `tf.function` concrete-function, or Flax/JAX trace equivalent. For a TF/Keras model, the preferred dynamic mode has no defined method; the agent may attempt PyTorch hooks, fail, and return `unable_to_inspect` despite claiming support, or silently fall back to static mode and lose data-dependent checks. | Add framework-specific dynamic tracing instructions: Keras callback / `model.predict` / `tf.function` concrete function; Flax `jax.eval_shape` / `jax.make_jaxpr`. Alternatively, scope dynamic mode explicitly to PyTorch and state that TF/Keras use static/graph inspection. Update the description and Inputs so the claimed support matches the documented method. |
| T2 | **Major** | **Blanket `bash: ask` violates least privilege, and the “pre-approved read-only” claim is contradicted by the unsandboxed-Python warning.** Line 11 grants `bash: ask`, which permits any command with per-command confirmation (`rm`, `curl`, `pip install`, etc.). Permissions line 30 says “only pre-approved read-only tracer commands may run,” but `ask` does not encode pre-approval or read-only; the same sentence correctly warns that Python is **not sandboxed** and can write or delete files despite `edit: deny`. The safety awareness is present, but the permission is broad and the read-only wording is false for Python. | Use a command allowlist map with the broad rule first and narrow rules last: `bash: { "*": deny, "python *": ask, "python3 *": ask }` (add other tracer commands only if needed). Keep the unsandboxed-Python warning. Reword to “only user-confirmed tracer commands; Python is neither read-only nor sandboxed.” Consider forbidding network/install commands and requiring a trusted model path. |
| T3 | Minor | **The Inputs section does not enumerate the six-field invocation envelope.** Handoff line 118 names `symptom`, `traceback`, `paths`, `expected`, `observed`, `context`; Inputs lines 33–36 list only model definition, representative batch, optional traceback, and optional expected shape contract. `symptom`, `paths`, `observed`, and `context` are absent. `paths` is especially important for locating the model under `read`/`grep`/`glob`, and `question: deny` prevents asking for it. | Add an “Invocation inputs (from Work Agent)” subsection listing all six fields with mappings: `paths` → model/dataset locations; `symptom` → reported failure; `context` → framework/device/AMP; `observed` → actual runtime shapes; `expected` → documented contract; `traceback` → optional crash text. Keep the domain inputs as derived from these. |
| T4 | Minor | **`unresolved` is defined as layer names but used to carry error text.** Outputs line 59 defines `unresolved` as “Layers whose shapes could not be inferred”; Failure Handling line 115 says emit `unable_to_inspect` “carrying the underlying error text (in `unresolved` and the finding `message`).” Consumers expecting layer names will receive an error string, and the error is duplicated in `message`. | Keep `unresolved` as layer names only. Put the underlying error text in the finding's `message` and `evidence` (or add a dedicated `error` field). If no layers can be listed, use `unresolved: []` and set `location`/`message` for the failure. |
| T5 | Minor | **The trace contract is internally inconsistent.** Integration Notes line 122 says “narrow the trace to just the layers near the failure point,” while line 123 says “Findings should include the full shape trace up to the failure point.” Outputs line 55 places `shape_trace` at the top level, not inside each finding. It is ambiguous whether to trace the whole model or only near the failure, and whether the trace is per-finding or report-level. | Define the scope precisely: “trace the full path from model input to the failure point, skipping unrelated branches.” Either add `shape_trace_to_failure` to each finding or state that the top-level `shape_trace` is the canonical full trace and must cover the failure path. Reconcile line 122 with line 123. |
| T6 | Minor | **No fallback is specified when `bash: ask` is denied or dynamic tracing is unavailable.** Failure Handling lines 113–115 cover no batch, unparseable model, unsupported framework, and forward-pass failure, but not user denial of a `bash` command, no GPU, OOM, missing tracer dependencies, or hook failures. The agent may stall or return a generic failure instead of falling back to static mode. | Add: “If a tracer command is denied or the dynamic environment is unavailable (no GPU, OOM, missing dependencies, hook failure), fall back to static inference, set `confidence: "low"`, and note the limitation in `evidence`/`summary`. Do not retry denied commands in a loop.” |
| T7 | Minor | **“Cross-reference” is ambiguous given `task: deny` and `skill: deny`.** Integration Notes lines 124–125 say “Cross-reference the Data Pipeline Agent” and “Cross-reference the Training Instability Agent,” but the agent cannot invoke subagents (`task: deny`) or skills (`skill: deny`). Non-Goals line 128 says the Work Agent consolidates and routes, but the wording could imply direct invocation. | Reword to “Recommend that the Work Agent consult the Data Pipeline Agent when …” and “Recommend that the Work Agent consult the Training Instability Agent when ….” State explicitly that direct subagent invocation is denied by design. |
| T8 | Minor | **Several important edge cases are not covered.** The file covers no batch, unparseable model, unsupported framework, and forward-pass failure. It does not cover: (a) the supplied “representative” batch not matching the documented input contract, which could be misdiagnosed as a model bug; (b) multi-input/multi-output models (dict/tuple batches, attention masks); (c) wrapped modules (`DataParallel`, `DDP`, `torch.compile`) where hooks may record the wrapper; (d) custom ops/C++ extensions where hooks see no intermediate tensors; (e) data-dependent control flow where one forward pass exercises only one branch. | Add a short “Edge cases” subsection: validate the batch against the input contract first and emit an input finding if it does not match; unwrap `module` for DDP/DataParallel; note skipped custom ops in `unresolved`; state which branch was exercised for conditional models and lower confidence; document dict/tuple input support. |
| T9 | Minor | **No severity-assignment guidance.** Outputs line 43 allows `high | medium | low`, but there are no criteria. The example uses `high`. Different runs may assign severity inconsistently, and the scale is not aligned with the Work Agent's or other subagents' scales. | Add a short rubric: `high` = blocks the forward pass or silently corrupts results; `medium` = latent/conditional risk; `low` = cosmetic, naming, or low-impact. Align with the Work Agent's consolidated severity scale. |
| T10 | Minor | **Static mode cannot populate all schema fields, but the schema does not allow unknown values.** `shape_trace` includes `dtype` and `device`; `first_observed_at` examples assume a forward pass (“first forward pass”). Static mode cannot know device and may not know dtype for every layer, yet the schema does not say whether fields may be null or `"unknown"`. This risks omission or, worse, fabricated values that contradict “Do not fabricate shapes.” | Allow `null` or `"unknown"` for `dtype`, `device`, and `first_observed_at` in static mode. State that unknown fields are omitted or marked `"unknown"`, never guessed. |
| T11 | Stylistic/Nitpick | **The example shows only a single finding, not the full output envelope.** Example Finding lines 90–103 is one finding object; it does not show `shape_trace`, `confidence`, `unresolved`, `summary`, or a multi-layer trace ending at a failure. Consumers cannot see how the pieces fit, and the “full shape trace” requirement is not demonstrated. | Add a compact full-output example with two or three `shape_trace` entries ending at the failure and one finding, or add a second example showing the envelope. |
| T12 | Stylistic/Nitpick | **The `[B, N]` vs. `[N, B]` broadcast wording is imprecise.** Line 83 says such ops “broadcast incorrectly instead of raising an error.” For `B != N` and neither dimension being 1, these shapes are not broadcastable and will raise; the silent bug occurs when `B == N` (or a dimension is 1). | Reword: “When `B == N` (or a dimension is 1), `[B, N]` and `[N, B]` broadcast elementwise with the wrong semantics instead of raising; when `B != N` they raise, which is the safer failure.” |
| T13 | Stylistic/Nitpick | **`steps: 12` may be tight for whole-model dynamic tracing, and there is no batching/early-exit guidance.** Tracing Modes says to register hooks on every module; for a large model, file discovery plus tracing can consume the budget. This is a budget concern, not a hard failure. | Add guidance to locate the model first, run one hook pass, and narrow to the failure path. Consider raising `steps` or documenting how to stay within the budget. |

---

## 3. Final severity counts

| Scope | Critical | Major | Minor | Stylistic/Nitpick | Total |
|---|---:|---:|---:|---:|---:|
| Target: `shape-dtype.md` | 0 | 2 | 8 | 3 | 13 |
| Cross-file (AGENTS.md + related agents/skills) | 0 | 2 | 5 | 1 | 8 |
| **Combined** | **0** | **4** | **13** | **4** | **21** |

---

## 4. Frontmatter-validation table

### Formal validation (audited file)

| File | YAML parse | Top-level keys found | Deprecated/invalid keys | Permission-shape check | Result |
|---|---|---|---|---|---|
| `/home/talha/Desktop/debugger/.opencode/agents/shape-dtype.md` | OK | `description`, `mode`, `steps`, `permission` | **None.** No `name`, no `tools`, no `maxSteps`, no `prompt`. | Singular `permission` object keyed by tool name. `bash: ask` is a valid flat action. `webfetch`, `websearch`, `todowrite`, `question` use flat `deny` (no per-argument maps). `external_directory` is a valid permission key per the schema. `steps: 12` is a positive integer. `mode: subagent` is valid. | **PASS** |

**Additional frontmatter notes for the target:**
- No `name` is set, which is correct for a file-based agent (name derives from the filename).
- No deprecated `tools` or `maxSteps` keys are present.
- `permission` is the correct singular key for agent config; the global-config `permission` deprecation does not apply to the agent-level `permission` field.
- `doom_loop` is not set. This is not required by the schema, but see cross-file X8 for a consistency note.
- The file body is the prompt; there is no duplicated `prompt:` field.

### Context files (spot-check only, not part of target pass/fail counts)

| File | Result | Notes |
|---|---|---|
| `/home/talha/Desktop/debugger/.opencode/agents/data-pipeline.md` | PASS (spot-check) | Allowed keys; no `name`/deprecated keys; uses blanket `bash: ask` (see X4). |
| `/home/talha/Desktop/debugger/.opencode/agents/training-instability.md` | PASS (spot-check) | Allowed keys; `bash` map places broad `"*": deny` first and narrow `ask` rules last (correct order); findings include per-finding `confidence`. |
| `/home/talha/Desktop/debugger/.opencode/agents/agent-reviewer.md` | PASS (spot-check) | Allowed keys; includes `doom_loop: deny`. |
| `/home/talha/Desktop/debugger/.opencode/skills/deploy-troubleshoot/SKILL.md` | PASS (spot-check) | `name` matches folder; only `name`/`description`; trigger-oriented description. |
| `/home/talha/Desktop/debugger/.opencode/skills/env-conflict/SKILL.md` | PASS (spot-check) | `name` matches folder; only `name`/`description`; trigger-oriented description. |
| `/home/talha/Desktop/debugger/.opencode/skills/numpy-serialization/SKILL.md` | PASS (spot-check) | `name` matches folder; only `name`/`description`; trigger-oriented description. |

---

## 5. Cross-file findings

| ID | Severity | Finding | Suggested fix | Files involved |
|---|---|---|---|---|
| X1 | **Major** | **AGENTS.md points to a non-existent canonical skill path.** Line 3 says skills are defined in `config/skills/`; line 117 says “Do not modify the skill files `config/skills/*/SKILL.md`.” The actual skills are in `.opencode/skills/{deploy-troubleshoot,env-conflict,numpy-serialization}/SKILL.md`. `agent-reviewer.md` line 27 correctly treats `.opencode/skills/**/SKILL.md` as canonical and `config/skills/` as optional legacy. AGENTS.md therefore treats a legacy/non-existent path as canonical, and its “do not modify” guard does not protect the real files. | Update AGENTS.md to `.opencode/skills/`. If legacy support is intended, mention both and explicitly mark `config/skills/` as optional legacy. | `AGENTS.md`, `agent-reviewer.md`, all three `SKILL.md` files |
| X2 | **Major** | **AGENTS.md is a skill-only harness and does not govern the multi-agent setup.** It defines only the three skills; it never mentions `data-pipeline`, `shape-dtype`, `training-instability`, `agent-reviewer`, the Work Agent, the six handoff fields (`symptom`, `traceback`, `paths`, `expected`, `observed`, `context`), the output envelope, or routing/priority. Each agent repeats the handoff contract verbatim, so there is no canonical definition and drift is likely. | Add an “Agent Harness” section to AGENTS.md defining the roster, the Work Agent's role, the six invocation fields, the shared findings envelope, routing/priority, and the read-only/no-edit policy. Have agents reference that section instead of duplicating the contract. | `AGENTS.md`, all four agent files |
| X3 | Minor | **The “Work Agent” / “primary Work Agent” is referenced but undefined in the repository.** `shape-dtype` lines 118, 121–123, and 128 depend on it; `data-pipeline` line 103 and `training-instability` line 102 use the same contract. No `work-agent.md` exists in `.opencode/agents/`, and no primary agent file is present. If the Work Agent is the invoking primary session agent, that is fine, but it is not documented. | Define the Work Agent in AGENTS.md (e.g., “the primary agent that invokes subagents and supplies the six invocation fields”) or add a primary agent file. Link the subagents to that definition. | `AGENTS.md`, `shape-dtype.md`, `data-pipeline.md`, `training-instability.md` |
| X4 | Minor | **Bash least-privilege posture is inconsistent across agents.** `training-instability.md` lines 7–16 use a narrow map: `"*": deny` first, then `tail`/`head`/`cat`/`grep`/`awk`/`sed`/`wc`/`journalctl` as `ask`. `shape-dtype.md` line 11 and `data-pipeline.md` line 11 use blanket `bash: ask`, allowing any command with confirmation. This is the same underlying issue as target T2, recorded here as a cross-file consistency problem. | Align `shape-dtype` and `data-pipeline` to command allowlists. For `shape-dtype`, use `"*": deny` then `python *`/`python3 *` as `ask`, keeping the unsandboxed warning. For `data-pipeline`, allow only read-only inspection commands. | `shape-dtype.md`, `data-pipeline.md`, `training-instability.md` |
| X5 | Minor | **The findings envelope is inconsistent across diagnostic agents.** `training-instability.md` line 56 includes `confidence: high | medium | low` inside each finding. `shape-dtype.md` line 58 has only a top-level `confidence: high | low`. `data-pipeline.md` has neither. A Work Agent consuming multiple subagent outputs must special-case confidence. | Standardize in AGENTS.md: either require per-finding confidence for all diagnostic agents or use top-level confidence only. Document the shared findings schema. | `AGENTS.md`, `shape-dtype.md`, `data-pipeline.md`, `training-instability.md` |
| X6 | Minor | **AGENTS.md's numpy-serialization example is out of scope for that skill and malformed.** Lines 25–29 use `ValueError: setting an array element with a incompatible shape`. `numpy-serialization/SKILL.md` line 10 says shape errors during array assignment occur before serialization and are out of scope; line 33 uses the corrected “an incompatible shape” and says to fix array construction/assignment, not serialization. The harness therefore trains the AI on an out-of-scope example and a malformed error string. | Replace it with an in-scope example such as `ValueError: Object arrays cannot be loaded when allow_pickle=False`, and fix the grammar (“an incompatible shape” if a shape example is retained as a cross-reference). | `AGENTS.md`, `numpy-serialization/SKILL.md` |
| X7 | Minor | **The skill harness is disconnected from the subagents.** AGENTS.md defines skill invocation rules for “the AI,” but all four subagents set `skill: deny` (`shape-dtype` line 17, `data-pipeline` line 16, `training-instability` line 25, `agent-reviewer` line 13). No subagent can invoke the skills; only the undefined Work Agent/primary agent can. The routing is undocumented, so it is unclear whether the skills are meant for the primary agent only or whether subagents should have selective access. | State in AGENTS.md that skills are invoked by the primary Work Agent, not subagents. If a subagent should use a skill (e.g., `env-conflict` for dependency issues), grant `skill: ask` selectively and document the mapping. | `AGENTS.md`, all four agent files |
| X8 | Stylistic/Nitpick | **`doom_loop` permission is inconsistent.** `agent-reviewer.md` line 18 sets `doom_loop: deny`; `shape-dtype`, `data-pipeline`, and `training-instability` omit it. If the default is allow, diagnostic agents could loop within their `steps` budget. This is a minor least-privilege/consistency gap. | Add `doom_loop: deny` to all subagents, or document the default and why it is acceptable. | `shape-dtype.md`, `data-pipeline.md`, `training-instability.md`, `agent-reviewer.md` |

No further cross-file findings beyond X1–X8.

---

## 6. Positive checks

The following were verified and passed:

1. **Frontmatter validity.** `shape-dtype.md` has valid YAML. The only top-level keys are `description`, `mode`, `steps`, and `permission`, all allowed for a file-based agent. There is no `name` key, which is correct because the name derives from the filename.
2. **No deprecated agent keys.** The file does not use `tools` or `maxSteps`. It uses `steps: 12`, which is the current key and a positive integer.
3. **Correct permission shape.** The file uses the singular `permission` object keyed by tool name, not `shell` or any alternate key. `external_directory` is a valid permission key per the schema.
4. **Flat-only tools use flat actions.** `webfetch`, `websearch`, `todowrite`, and `question` are all set to the flat action `deny`; none uses a per-argument map. `bash: ask` is a flat action, which is schema-valid for `bash` (it also accepts a rule map).
5. **No prompt duplication.** The file body is the prompt; there is no duplicated `prompt:` field.
6. **Purpose is clear and scoped.** The purpose — tracing shapes, dtypes, and devices statically or dynamically to catch mismatches and silent broadcasting — is specific and distinguishable from data-quality inspection and optimization-instability analysis. The Non-Goals explicitly exclude semantic shape correctness and applying fixes.
7. **Checks are concrete.** The five check categories (shape mismatches, dtype conflicts, device mismatches, silent broadcasting, dimension ordering) include recognizable examples such as 4D-to-`Linear`, `NCHW` vs. `NHWC`, mixed `float32`/`bfloat16`, CPU/GPU splits, `[B, 1]` vs. `[B]` broadcasting, and `batch_first` mismatches.
8. **Static and dynamic modes are explained.** The file states the trade-offs, prefers dynamic mode when a representative batch is available, and falls back to static mode for pre-flight checks before data is loaded.
9. **Failure behavior covers the required cases.** No representative batch → static trace with `confidence: "low"` and unresolved layers; unparseable model, unsupported framework, or failed forward pass → `confidence: "low"` plus an `unable_to_inspect` finding; and the file explicitly says “Do not fabricate shapes” in both failure paths.
10. **Output schema is complete and internally consistent.** It includes `findings`, `shape_trace`, `confidence`, `unresolved`, and `summary`; each finding has `severity`, `category`, `location`, `first_observed_at`, `message`, `evidence`, `expected`, `actual`, `suggested_fix`, and `rationale`. The category enum includes `unable_to_inspect`, matching the failure handling.
11. **Example matches the finding schema.** The Example Finding is a valid finding object: `severity: "high"`, `category: "shape_mismatch"`, a location, a first-observed value, evidence, expected/actual shapes, a suggested fix, and a rationale. The expected `[B, 512]` and actual `[B, 16, 512]` are consistent with the message.
12. **Handoff contract is stated.** The Handoff section names all six invocation fields — `symptom`, `traceback`, `paths`, `expected`, `observed`, and `context` — and correctly states that `expected`/`actual` in the findings correspond to the Work Agent's `expected`/`observed` inputs.
13. **Cross-references resolve.** “Data Pipeline Agent” maps to `data-pipeline.md`, and “Training Instability Agent” maps to `training-instability.md`; both files exist. The cross-references are complementary rather than duplicative: data-dependent shapes go to the Data Pipeline Agent, and dtype/device/AMP issues that later surface as NaNs go to the Training Instability Agent.
14. **No broken skill references.** `shape-dtype` references no skills, so there is no dangling skill link from the target. The repository's three skill folders all contain `SKILL.md` files with names matching their folder names.
15. **Permissions are mostly least-privilege.** `edit`, `task`, `todowrite`, `question`, `webfetch`, `websearch`, `skill`, and `external_directory` are denied; only `read`, `grep`, `glob`, `list` are allowed, with `bash: ask`. The unsandboxed-Python risk is explicitly acknowledged, which is good safety awareness even though the broad `bash` permission remains a Major issue.
16. **No rule-order conflict.** All permission entries are flat actions for distinct tools, so there is no broad-rule/narrow-rule ordering conflict in the target. The target does not use a nested `bash` map that could be ordered incorrectly.
17. **Scope boundaries with other agents are documented.** The file cross-references the Data Pipeline Agent for data-dependent shapes and the Training Instability Agent for dtype/device/AMP fallout, and the Non-Goals state that the primary Work Agent consolidates and routes findings. This reduces overlap with `data-pipeline.md` and `training-instability.md`.
18. **Context files are structurally sound on spot-check.** `data-pipeline.md`, `training-instability.md`, and `agent-reviewer.md` use valid agent frontmatter with allowed keys and no `name` or deprecated keys. `training-instability.md` places the broad `"*": deny` bash rule first and the narrow `ask` rules last, which is the correct order. The three skills have `name` fields matching their folder names and trigger-oriented descriptions.
19. **No missing inputs in the audited scope.** The target file exists and is readable. All agent files referenced by the target exist. No skill files are referenced by the target, so there is no missing skill input to report.

---

## 7. Overall verdict

The audited file is **not clean**. `/home/talha/Desktop/debugger/.opencode/agents/shape-dtype.md` is structurally sound, has valid frontmatter, a clear purpose, a concrete output schema, and strong failure handling, but it remains **Needs Fix** because of two Major issues:

- **T1:** TF/Keras support is claimed in the Inputs, but dynamic tracing is documented only as PyTorch forward hooks; there is no Keras/`tf.function`/Flax equivalent, so the preferred dynamic mode is undefined for a claimed-supported framework.
- **T2:** Blanket `bash: ask` is a least-privilege and safety gap; the “pre-approved read-only tracer commands” wording is not enforced by the permission and is contradicted by the file's own warning that Python is unsandboxed and can write or delete files despite `edit: deny`.

The file also has **8 Minor issues** (T3–T10) and **3 Stylistic/Nitpick issues** (T11–T13), all enumerated in section 2. These cover the incomplete Inputs envelope, `unresolved` schema misuse, the inconsistent trace contract, missing fallback when `bash` is denied, ambiguous cross-reference routing, uncovered edge cases, missing severity guidance, static-mode field limitations, and example/wording nits.

Cross-file, there are **2 Major issues**:

- **X1:** `AGENTS.md` points to `config/skills/` as the canonical skill location, but the actual skills are in `.opencode/skills/`; `agent-reviewer.md` treats `config/skills/` as optional legacy. This is a stale-path contradiction that also leaves the real skill files outside the “do not modify” guard.
- **X2:** `AGENTS.md` is a skill-only harness and does not define the multi-agent roster, the Work Agent, the six-field handoff contract, the shared findings envelope, or routing. The handoff contract is duplicated across agents, creating drift risk.

Cross-file Minors X3–X7 and Nitpick X8 cover the undefined Work Agent, inconsistent bash least-privilege posture, inconsistent findings confidence envelopes, the out-of-scope numpy example in `AGENTS.md`, the disconnected skill harness, and the inconsistent `doom_loop` permission.

The target file's frontmatter is clean, and no Critical issues were found. The remaining work is to fix the four Major issues (T1, T2, X1, X2) and then address the Minor/Nitpick items listed above.

---

## 8. Explicit Critical statement

No Critical issues remain.
