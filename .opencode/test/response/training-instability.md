# Training Instability Agent Audit — `/home/talha/Desktop/debugger/.opencode/agents/training-instability.md`

## Scope inventory

**Audited file (1):**
- `/home/talha/Desktop/debugger/.opencode/agents/training-instability.md`

**Context/reference files read (not formally audited; spot-checked for cross-file consistency):**
- `/home/talha/Desktop/debugger/.opencode/agents/agent-reviewer.md`
- `/home/talha/Desktop/debugger/.opencode/agents/data-pipeline.md`
- `/home/talha/Desktop/debugger/.opencode/agents/shape-dtype.md`
- `/home/talha/Desktop/debugger/AGENTS.md`
- `/home/talha/Desktop/debugger/.opencode/skills/deploy-troubleshoot/SKILL.md`
- `/home/talha/Desktop/debugger/.opencode/skills/env-conflict/SKILL.md`
- `/home/talha/Desktop/debugger/.opencode/skills/numpy-serialization/SKILL.md`

**Repository inventory vs. this invocation:** the repository contains four agent files and three skill files. This invocation's audit target is the single `training-instability` subagent; the other files are read as context and spot-checked, but are not assigned pass/fail status here. All referenced agents exist. The referenced `customize-opencode` skill does not exist in this repository (see X8); schema was validated against the official `https://opencode.ai/config.json`.

---

## 1. Summary table

| File | Status | Critical | Major | Minor | Stylistic/Nitpick |
|---|---|---:|---:|---:|---:|
| `/home/talha/Desktop/debugger/.opencode/agents/training-instability.md` | **Needs Fix** | 0 | 2 | 10 | 4 |

Status rationale: frontmatter is valid and the agent is usable, but there are two Major issues — the Handoff/Inputs contract mismatch and write-capable bash commands under `edit: deny` — plus a set of Minors. No Critical issue.

---

## 2. Per-file detail

### `/home/talha/Desktop/debugger/.opencode/agents/training-instability.md`

**Status:** Needs Fix — 0 Critical, 2 Major, 10 Minor, 4 Stylistic/Nitpick.

| ID | Severity | Issue | Suggested fix |
|---|---|---|---|
| M1 | **Major** | **Inputs vs Handoff contract mismatch (lines 41–47 vs 102).** `Inputs` enumerates loss curve, grad norms, activation stats, architecture, optimizer/LR, and first-observed step. `Handoff` then declares a *different* six-field envelope (`symptom`, `traceback`, `paths`, `expected`, `observed`, `context`) as "invocation inputs," mapping `expected`/`actual` → `expected`/`observed`. None of the six fields appear in `Inputs`; `traceback` is irrelevant to loss-curve analysis. The reader cannot tell what the agent actually receives. | Add an "Invocation inputs (from Work Agent)" subsection enumerating the six fields with mappings (`paths` → log locations, `symptom` → reported instability, `context` → optimizer/LR/AMP, `observed` → actual values, `expected` → expected values, `traceback` → optional). Keep domain inputs as derived from these, or drop unused fields. |
| M2 | **Major** | **`edit: deny` is undermined by write-capable bash commands (lines 6, 13–14, 39).** `sed *` and `awk *` are `ask`-allowed; `sed -i` and `awk '...' > file` / `cat ... > file` can write/truncate. Line 39 only warns about `sed -i`, not `awk`/`cat` redirection, so the stated read-only guarantee is not enforceable (mitigated by the `ask` gate, hence Major not Critical). | Remove `sed`/`awk`/`cat` from the bash map and rely on `read`/`grep`/`glob`, or narrow patterns to read-only forms and explicitly forbid redirection and in-place edits: "No `-i`, no `>`, no `>>`, no process substitution." Add the same unsandboxed-bash caveat used in `data-pipeline.md`. |
| m1 | Minor | **"primary Work Agent" / "Work Agent" is undefined (lines 102, 122, 126, 46).** No `work-agent.md` or primary agent file exists, and `AGENTS.md` never defines it. Handoff target is an undocumented alias. | Define the Work Agent in `AGENTS.md` (the primary agent that invokes subagents and supplies the envelope) or add a primary agent file. |
| m2 | Minor | **No severity rubric (line 54).** `high \| medium \| low` is allowed with no criteria, risking inconsistent severity across runs and vs. other subagents. | Add a rubric (e.g. high = NaN/divergence already occurring; medium = latent/conditional; low = cosmetic). |
| m3 | Minor | **Example is a single finding, not the documented envelope (lines 50–69 vs 104–119).** Schema is `{ "findings": [...], "summary": ... }`; the example is one bare object. Consumers can't see how it wraps. | Show a full-envelope example (or state the example is one element of `findings`). |
| m4 | Minor | **`first_observed_at` is required but undefined for `unable_to_inspect` / no-timestamp cases (lines 58, 99).** Failure Handling tells the agent to emit that category without saying what to put in the required field. | Allow `null`/`"unknown"` for `first_observed_at`, or specify placeholder handling. |
| m5 | Minor | **Failure Handling gaps (lines 97–99).** Covers missing grad/activation stats and unreadable paths, but not: no log supplied at all, unsupported log format, bash command denied, or `tail -f` / `journalctl -f` blocking the agent. | Add: fall back to available signals, mark reduced confidence, never retry denied commands in a loop, and forbid follow-mode (`-f`). |
| m6 | Minor | **`journalctl *` contradicts "should target supplied log paths" (lines 16, 39).** `journalctl` reads system logs, not supplied paths, and can surface unrelated system data. | Remove `journalctl` or carve out an explicit exception with a stated purpose. |
| m7 | Minor | **Description lacks an explicit trigger (line 2).** It says what it analyzes but not "Use when…" (compare `env-conflict/SKILL.md`). | Append e.g. "Use when training loss becomes NaN/Inf, gradients explode/vanish, ReLUs die, or loss plateaus/oscillates." |
| m8 | Minor | **`steps: 10` is inconsistent with siblings (12) and has no budget guidance (lines 4, 36).** Multi-file log sweeps may exhaust 10 iterations. | Align to 12 or document a discovery-first / early-exit strategy. |
| m9 | Minor | **`doom_loop` not denied, unlike `agent-reviewer.md:18` (lines 5–27).** Consistency/least-privilege gap. | Add `doom_loop: deny`. |
| m10 | Minor | **"Should consume findings from …" mechanism is unclear given `task: deny` (lines 122–124).** There is no input field for prior findings; it only works if passed via `context`. | State that prior Work Agent / Data Pipeline / Shape-Dtype findings arrive via the `context` invocation field. |
| m11 | Minor | **Broad read access (lines 11, 17).** `read: allow` + `cat *` can read any workspace file (configs/secrets). `external_directory: deny` limits scope but not sensitivity. | Note that reads should be limited to supplied paths; consider scoping where supported. |
| s1 | Stylistic/Nitpick | **`grep` is both a bash `ask` command and an allowed tool (lines 12, 18).** Redundant. | Drop `grep` from the bash map; use the `grep` tool. |
| s2 | Stylistic/Nitpick | **Pseudo-JSON enum strings (lines 54–55).** `"high \| medium \| low"` inside a ```json fence is not a real enum. | Use a JSON-Schema-style note or placeholder comments. |
| s3 | Stylistic/Nitpick | **Section order differs (line 49 vs 71).** `Outputs` precedes `Checks It Performs` here (matches `shape-dtype` but not `data-pipeline`). | Harmonize section order across agents. |
| s4 | Stylistic/Nitpick | **Optional `color`/`model` absent.** | Not required; leave as-is or set for UI consistency. |

---

## 3. Final severity counts

| Scope | Critical | Major | Minor | Stylistic/Nitpick | Total |
|---|---:|---:|---:|---:|---:|
| Target: `training-instability.md` | 0 | 2 | 11 | 4 | 17 |
| Cross-file (AGENTS.md + related agents/skills) | 0 | 2 | 6 | 0 | 8 |
| **Combined** | **0** | **4** | **17** | **4** | **25** |

---

## 4. Frontmatter-validation table

### Formal validation (audited file)

| File | YAML parse | Top-level keys found | Deprecated/invalid keys | Permission-shape check | Result |
|---|---|---|---|---|---|
| `/home/talha/Desktop/debugger/.opencode/agents/training-instability.md` | OK | `description`, `mode`, `steps`, `permission` | **None.** No `name`, no `tools`, no `maxSteps`, no `prompt`. | Singular `permission` object keyed by tool. `todowrite`/`question`/`webfetch`/`websearch` use flat actions; `bash` nested map valid; `steps: 10` positive int; `mode: subagent` valid. | **PASS** |

**Additional frontmatter notes for the target:**
- No `name` is set, which is correct for a file-based agent (name derives from the filename).
- No deprecated `tools` or `maxSteps` keys are present.
- `permission` is the correct singular key for agent config.
- `doom_loop` is not set (see X6 / m9).
- The file body is the prompt; there is no duplicated `prompt:` field.
- Bash rule order is correct: broad `"*": deny` first, narrow `ask` rules last (matches opencode's last-match-wins semantics).

### Context files (spot-check only, not part of target pass/fail counts)

| File | Result | Notes |
|---|---|---|
| `/home/talha/Desktop/debugger/.opencode/agents/data-pipeline.md` | PASS (spot-check) | Allowed keys; no `name`/deprecated keys; uses blanket `bash: ask` (see X3). |
| `/home/talha/Desktop/debugger/.opencode/agents/shape-dtype.md` | PASS (spot-check) | Allowed keys; uses blanket `bash: ask` (see X3). |
| `/home/talha/Desktop/debugger/.opencode/agents/agent-reviewer.md` | PASS (spot-check) | Allowed keys; includes `doom_loop: deny`. |
| `/home/talha/Desktop/debugger/.opencode/skills/deploy-troubleshoot/SKILL.md` | PASS (spot-check) | `name` matches folder; only `name`/`description`. |
| `/home/talha/Desktop/debugger/.opencode/skills/env-conflict/SKILL.md` | PASS (spot-check) | `name` matches folder; only `name`/`description`. |
| `/home/talha/Desktop/debugger/.opencode/skills/numpy-serialization/SKILL.md` | PASS (spot-check) | `name` matches folder; only `name`/`description`. |

---

## 5. Cross-file findings

| ID | Severity | Finding | Suggested fix | Files involved |
|---|---|---|---|---|
| X1 | **Major** | **AGENTS.md points to a non-existent canonical skill path.** Lines 3 and 117 reference `config/skills/`, which does not exist; the actual skills are in `.opencode/skills/`. The "do not modify" guard protects the wrong path. | Update AGENTS.md to `.opencode/skills/` (mark `config/skills/` as optional legacy if intended). | `AGENTS.md`, all three `SKILL.md` files |
| X2 | **Major** | **AGENTS.md is a skill-only harness and does not govern the multi-agent setup.** It never defines the agent roster, the Work Agent, the six-field envelope, or routing. Each agent duplicates the contract, so drift is likely. | Add an "Agent Harness" section to AGENTS.md defining roster, Work Agent role, envelope, routing, and read-only policy; have agents reference it. | `AGENTS.md`, all four agent files |
| X3 | Minor | **Bash least-privilege is inconsistent across agents.** `training-instability` uses a tight allowlist; `data-pipeline`/`shape-dtype` use blanket `bash: ask`. | Align siblings to command allowlists. | `shape-dtype.md`, `data-pipeline.md`, `training-instability.md` |
| X4 | Minor | **Findings envelope is inconsistent.** `training-instability` has per-finding `confidence`; `shape-dtype` has top-level; `data-pipeline` has none. | Standardize in AGENTS.md. | `AGENTS.md`, all diagnostic agents |
| X5 | Minor | **Skill harness is disconnected from subagents.** All four subagents set `skill: deny`. | Document that skills are for the primary Work Agent, or grant selectively. | `AGENTS.md`, all four agent files |
| X6 | Minor | **`doom_loop` denied only in `agent-reviewer`.** | Add `doom_loop: deny` to all subagents. | `shape-dtype.md`, `data-pipeline.md`, `training-instability.md`, `agent-reviewer.md` |
| X7 | Minor | **AGENTS.md numpy-serialization example is out of scope and malformed (lines 25–29).** Uses `ValueError: setting an array element with a incompatible shape`; `numpy-serialization/SKILL.md` says shape errors during array assignment are out of scope. | Replace with an in-scope example such as `ValueError: Object arrays cannot be loaded when allow_pickle=False`, and fix grammar. | `AGENTS.md`, `numpy-serialization/SKILL.md` |
| X8 | Note | **No `customize-opencode` skill exists in the repo** (`.opencode/skills/` has only the three skills). | Schema was validated against the official `config.json`; consider adding the referenced skill or fixing the instruction. | `.opencode/skills/` |

No further cross-file findings beyond X1–X8.

---

## 6. Positive checks

The following were verified and passed:

1. **Frontmatter validity.** Valid YAML; only allowed top-level keys (`description`, `mode`, `steps`, `permission`); no `name`, no deprecated `tools`/`maxSteps`, no duplicated `prompt:` body.
2. **Correct bash rule order.** Broad `"*": deny` first, narrow `ask` rules last — matches opencode's last-match-wins semantics.
3. **Correct permission shape.** `todowrite`/`question`/`webfetch`/`websearch` use flat actions; `bash` nested map is schema-valid.
4. **Purpose is narrow and distinct.** Non-Goals explicitly prevent overlap with the primary Work Agent and architecture review.
5. **Checks are concrete.** NaN/Inf, exploding/vanishing gradients, dead ReLUs, plateau vs. converged, oscillation — with good examples.
6. **Failure Handling forbids fabricating** gradient/activation values and handles unreadable paths.
7. **Output schema and Example Finding share consistent field names.**
8. **Cross-references resolve.** Data Pipeline Agent → `data-pipeline.md`, Shape/Dtype Agent → `shape-dtype.md`; both exist.
9. **Least-privilege posture is otherwise strong.** `edit`, `task`, `todowrite`, `question`, `webfetch`, `websearch`, `skill`, `external_directory` all denied.

---

## 7. Overall verdict

**Needs changes.** The audited file is structurally sound with valid frontmatter, a clear purpose, concrete checks, and a consistent output schema, but it remains **Needs Fix** because of two Major issues:

- **M1:** The `Inputs` domain-signal list does not match the six-field Handoff envelope, so the actual invocation contract is ambiguous.
- **M2:** `edit: deny` is undermined by write-capable `sed`/`awk`/`cat` commands; the read-only guarantee is not enforceable as written.

The file also has **11 Minor issues** (m1–m11) and **4 Stylistic/Nitpick issues** (s1–s4), enumerated in section 2.

Cross-file, there are **2 Major issues**:

- **X1:** `AGENTS.md` points to `config/skills/` as canonical, but the real skills are in `.opencode/skills/`.
- **X2:** `AGENTS.md` does not define the multi-agent roster, Work Agent, six-field handoff contract, shared findings envelope, or routing, causing contract drift.

Cross-file Minors X3–X7 and Note X8 cover inconsistent bash least-privilege, inconsistent confidence envelopes, the disconnected skill harness, inconsistent `doom_loop` permission, the out-of-scope numpy example, and the missing `customize-opencode` skill.

The remaining work is to fix the four Major issues (M1, M2, X1, X2) and then address the Minor/Nitpick items listed above.

---

## 8. Explicit Critical statement

**No Critical issues remain.** The file needs changes to resolve the 2 Major issues (M1 handoff/inputs contract; M2 write-capable bash under `edit: deny`) before it is considered clean.
