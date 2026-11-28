# Data Pipeline Agent Review — `/home/talha/Desktop/debugger/.opencode/agents/data-pipeline.md`

## Scope inventory

**Formally audited (1):**
- `/home/talha/Desktop/debugger/.opencode/agents/data-pipeline.md`

**Context/reference files read (not assigned pass/fail status, per the narrowed scope):**
- `/home/talha/Desktop/debugger/AGENTS.md`
- `/home/talha/Desktop/debugger/.opencode/agents/agent-reviewer.md`
- `/home/talha/Desktop/debugger/.opencode/agents/shape-dtype.md`
- `/home/talha/Desktop/debugger/.opencode/agents/training-instability.md`
- `/home/talha/Desktop/debugger/.opencode/skills/numpy-serialization/SKILL.md`
- `/home/talha/Desktop/debugger/.opencode/skills/env-conflict/SKILL.md`
- `/home/talha/Desktop/debugger/.opencode/skills/deploy-troubleshoot/SKILL.md`

**Inventory note:** the `glob` tool did not traverse the hidden `.opencode/` directory, so directory reads were used to enumerate files. The repository contains four agent files and three skill folders, all readable. A stored prior evaluation also exists at `.opencode/test/response/data-pipeline.md`; it is referenced as context in cross-file finding X9, not audited as an agent/skill file.

---

## 1. Summary table

| File | Status | Critical | Major | Minor | Stylistic/Nitpick |
|---|---|---:|---:|---:|---:|
| `/home/talha/Desktop/debugger/.opencode/agents/data-pipeline.md` | **Needs Fix** | 0 | 2 | 11 | 4 |

**Status rationale:** frontmatter is schema-valid and the agent is usable, but there are two Major issues: the `Inputs` section does not match the six-field Handoff invocation contract, and blanket `bash: ask` contradicts the stated read-only inspection policy. No Critical issue.

---

## 2. Per-file detail

### `/home/talha/Desktop/debugger/.opencode/agents/data-pipeline.md`

**Status:** Needs Fix — 0 Critical, 2 Major, 11 Minor, 4 Stylistic/Nitpick.

| ID | Severity | Issue | Suggested fix |
|---|---|---|---|
| D1 | **Major** | **`Inputs` vs `Handoff` invocation-contract mismatch (lines 32–37 vs 102–103).** `Inputs` lists domain signals (dataset paths, dataloader config, label column, preprocessing pipeline, optional feature schema). `Handoff` then declares a different six-field envelope — `symptom`, `traceback`, `paths`, `expected`, `observed`, `context` — as "invocation inputs supplied by the Work Agent." None of the six appear in `Inputs`; `paths` is essential for locating datasets and is absent; `traceback` is largely irrelevant to dataset inspection; and with `question: deny` the agent cannot ask for missing values. The Handoff also says these fields "are not output fields," yet the `Outputs` schema includes `expected` as an output field. The actual received contract is ambiguous. | Add an "Invocation inputs (from Work Agent)" subsection enumerating all six fields with mappings (`paths` → dataset/dataloader locations; `symptom` → reported training symptom; `context` → framework/scale/task type; `observed` → actual values; `expected` → expected values; `traceback` → optional). Reconcile the "not output fields" sentence with the schema's `expected` field, or rename the output field to `expected_value` to avoid collision. Keep the domain inputs as derived from the envelope. |
| D2 | **Major** | **Blanket `bash: ask` contradicts the stated read-only policy (lines 11, 30).** `Permissions` says "Restrict commands to read-only inspection (no writes, deletes, installs, or network mutations)," but `bash: ask` permits any command after confirmation (`rm`, `curl`, `pip install`, redirection, etc.). The same section correctly warns that Python execution is **not sandboxed** and can write or delete files despite `edit: deny`, so the read-only guarantee is not enforceable. Because every command is user-confirmed and the agent is told never to run untrusted code, this is Major rather than Critical. | Replace the flat `bash: ask` with a rule map, broad rule first and narrow rules last: `bash: { "*": deny, "python *": ask, "python3 *": ask }` plus any specific read-only inspection commands actually needed. Keep the unsandboxed-Python warning, explicitly forbid redirection/`-i`/installs/network mutations, and reword to "only user-confirmed inspection commands; Python is neither read-only nor sandboxed." |
| D3 | Minor | **`unable_to_inspect` failure path leaves required schema fields undefined (lines 84–93, 100).** The schema presents `expected`, `actual`, `suggested_fix`, and `rationale` as fields of every finding, but `Failure Handling` only specifies `category`, `location`, `message`, and `evidence` for the `unable_to_inspect` path. A downstream consumer expecting uniform objects may receive inconsistent findings. | Mark `expected`/`actual`/`suggested_fix`/`rationale` as optional for `unable_to_inspect`, or specify placeholders (e.g. `expected: "dataset readable"`, `actual: "unreadable"`, `suggested_fix: "provide a readable path"`). |
| D4 | Minor | **Category taxonomy is not explicitly mapped to section headings (lines 84, 39–76).** Enum values (`train_test_shift`, `corrupted_sample`, `dataloader_issue`) differ from headings ("Train/test distribution mismatch," "Corrupted or degenerate samples," "Dataloader-level issues"). The enum also has no dedicated value for temporal leakage, missing stratification, or preprocessing-fit leakage, so those must be shoehorned into `train_test_shift`, `split_overlap`, `normalization`, or `label_leakage`. | Add a one-line mapping from each check section to its category value, or rename the enum to match headings. Consider adding `temporal_leakage`, `missing_stratification`, and `preprocessing_leakage`, or explicitly state which category absorbs them. |
| D5 | Minor | **Group leakage is duplicated/contradicted across sections (lines 44, 59, 70).** Section 1 says "row-level and group overlap is covered under Split overlap (section 6)," but section 4 ("Missing stratification") re-introduces "same patient/user appearing in both train and test," which is the same group-leakage example section 6 lists. This risks double-reporting the same issue under two categories. | Keep the group-overlap example solely in section 6. Make section 4 strictly about stratification of the split (e.g. random split on an imbalanced dataset) and reference section 6 for the overlap check. |
| D6 | Minor | **KS test is recommended for "per feature" comparison without a categorical caveat (line 57).** The Kolmogorov–Smirnov test is for continuous distributions; applying it to categorical or low-cardinality features is invalid and can produce misleading shift findings. | Specify KS test for continuous features and a categorical-appropriate comparison (chi-square, population stability index, or per-category frequency comparison) for categorical features. |
| D7 | Minor | **`Inputs` omit configuration needed to evaluate several checks (lines 32–37).** Section 2 asks whether imbalance has "corresponding handling (class weights, resampling, focal loss)," but no loss/class-weight config is listed. Section 3 checks train-vs-inference normalization mismatch, but inference preprocessing is not listed. Section 4 needs entity/group IDs for stratification, which are not listed. | Add optional inputs: loss function / class weights / resampling config; inference-time preprocessing config; group/entity ID columns for grouped splits. If absent, require the agent to mark the finding as "unconfirmed" rather than asserting a defect. |
| D8 | Minor | **`Failure Handling` has gaps (lines 99–100).** It covers missing/unreadable/unsupported dataset paths but not: user denying a `bash` command; an empty dataset (zero rows); a missing or misnamed label column; a missing dataloader config; statistical libraries (e.g. `scipy`) unavailable; or OOM while sampling a large dataset. With `question: deny`, the agent cannot ask for the missing pieces. | Add explicit fallbacks: emit `unable_to_inspect` for a missing label column/dataloader config; skip unavailable statistical tests and lower confidence; note denial of a bash command without retrying in a loop; sample or stream large datasets to avoid OOM. |
| D9 | Minor | **Description lacks an explicit trigger and omits dataloader-level issues (line 2).** It lists leakage, imbalance, normalization, shift, overlap, and corruption but not shuffle/augmentation/sampler problems that section 7 covers. It also says what the agent inspects rather than when to invoke it. | Append a trigger, e.g. "Use when training loss stalls, validation metrics look too good, or data quality is suspected," and include dataloader configuration issues in the description. |
| D10 | Minor | **`doom_loop` is not denied (lines 5–18).** `agent-reviewer.md` sets `doom_loop: deny`; this agent omits it. If the default is allow, the agent could loop within its `steps` budget. | Add `doom_loop: deny` for consistency and least privilege. |
| D11 | Minor | **No reciprocal handoff to the Shape/Dtype Agent (lines 121–124).** `shape-dtype.md` cross-references the Data Pipeline Agent for data-dependent shapes, padding, and collation, but this file does not reciprocate. The Integration Notes also say "before the Training Instability Agent," which could be misread as direct invocation despite `task: deny`. | Add: "When shapes are data-dependent (variable-length sequences, padding/collation), recommend the Work Agent consult the Shape/Dtype Agent." Clarify that the Work Agent orchestrates the sequencing; this agent does not invoke siblings directly. |
| D12 | Minor | **Example Finding is a bare finding object, not the documented envelope (lines 105–119 vs 79–97).** The schema is `{ "findings": [...], "summary": "..." }`, but the example shows one finding with no `findings` array and no `summary`. The finding's own fields are consistent with the schema. | Show the full envelope with the example finding inside `findings` and a `summary`, or state explicitly that the example is one element of the `findings` array. |
| D13 | Minor | **No severity rubric for `high | medium | low` (line 83).** There are no criteria, so severity may be assigned inconsistently across runs and across sibling agents. | Add a short rubric: `high` = invalidates evaluation or blocks training; `medium` = latent/conditional quality risk; `low` = cosmetic or low-impact. Align with the Work Agent's consolidated scale. |
| D14 | Stylistic/Nitpick | **Section order differs from a sibling (lines 39–97).** This file places `Checks It Performs` before `Outputs`; `training-instability.md` places `Outputs` first. | Harmonize section order across the diagnostic agents. |
| D15 | Stylistic/Nitpick | **Strong unsupported claim in the Purpose (line 24).** "Most 'the model just isn't learning' complaints trace back here, not to the model architecture" is an overstatement with no basis in the file. | Soften to "A common cause of …" or remove the frequency claim. |
| D16 | Stylistic/Nitpick | **`steps: 12` has no budget guidance (lines 4, 27).** Sampling guidance appears only in Integration Notes; there is no instruction to locate inputs first, sample, and early-exit to stay within the budget. | Add a brief budget note: locate inputs first, sample large datasets, and stop once the six check classes are covered. |
| D17 | Stylistic/Nitpick | **`Config` section only restates `steps` (lines 26–27).** It adds little beyond the frontmatter. | Merge the note into `Permissions` or a short "Budget" line, or leave as-is for symmetry with siblings. |

---

## 3. Final severity counts

| Scope | Critical | Major | Minor | Stylistic/Nitpick | Total |
|---|---:|---:|---:|---:|---:|
| Target: `data-pipeline.md` | 0 | 2 | 11 | 4 | 17 |
| Cross-file (`AGENTS.md` + related agents/skills) | 0 | 2 | 6 | 0 | 8 (+1 Note) |
| **Combined** | **0** | **4** | **17** | **4** | **25 (+1 Note)** |

---

## 4. Frontmatter-validation table

### Formal validation (audited file)

| File | YAML parse | Top-level keys found | Deprecated/invalid keys | Permission-shape check | Result |
|---|---|---|---|---|---|
| `/home/talha/Desktop/debugger/.opencode/agents/data-pipeline.md` | OK | `description`, `mode`, `steps`, `permission` | **None.** No `name`, no `tools`, no `maxSteps`, no `prompt`. | Singular `permission` object keyed by tool name. `bash: ask` is a valid flat action (a rule map is also allowed, but not required). `todowrite`, `question`, `webfetch`, `websearch` are flat `deny` — no per-argument maps. `doom_loop` is omitted (optional, but see D10). `steps: 12` is a positive integer; `mode: subagent` is valid. `skill` and `external_directory` are valid permission keys. | **PASS** |

**Additional frontmatter notes for the target:**
- No `name` key, correct for a file-based agent (name derives from the filename).
- No deprecated `tools` or `maxSteps` keys.
- `permission` is the correct singular key for agent config.
- The file body is the prompt; there is no duplicated `prompt:` field.
- No nested `bash` map exists, so there is no broad/narrow rule-order conflict. If D2 is fixed with a map, put `"*": deny` first and narrow `ask` rules last.
- `bash: ask` is schema-valid but see D2 for the least-privilege concern.

### Context files (spot-check only, not part of the target pass/fail counts)

| File | Result | Notes |
|---|---|---|
| `/home/talha/Desktop/debugger/AGENTS.md` | N/A | Not an agent/skill file; no frontmatter. Harness contract only. |
| `/home/talha/Desktop/debugger/.opencode/agents/agent-reviewer.md` | PASS (spot-check) | Allowed keys; no `name`/deprecated keys; includes `doom_loop: deny`. |
| `/home/talha/Desktop/debugger/.opencode/agents/shape-dtype.md` | PASS (spot-check) | Allowed keys; no `name`/deprecated keys; uses blanket `bash: ask` (same issue as D2). |
| `/home/talha/Desktop/debugger/.opencode/agents/training-instability.md` | PASS (spot-check) | Allowed keys; `bash` map places broad `"*": deny` first and narrow `ask` rules last (correct order). |
| `/home/talha/Desktop/debugger/.opencode/skills/numpy-serialization/SKILL.md` | PASS (spot-check) | `name: numpy-serialization` matches folder; only `name`/`description`; trigger-oriented description. |
| `/home/talha/Desktop/debugger/.opencode/skills/env-conflict/SKILL.md` | PASS (spot-check) | `name: env-conflict` matches folder; only `name`/`description`; trigger-oriented description. |
| `/home/talha/Desktop/debugger/.opencode/skills/deploy-troubleshoot/SKILL.md` | PASS (spot-check) | `name: deploy-troubleshoot` matches folder; only `name`/`description`; trigger-oriented description. |

---

## 5. Cross-file findings

| ID | Severity | Finding | Suggested fix | Files involved |
|---|---|---|---|---|
| X1 | **Major** | **`AGENTS.md` points to a non-existent canonical skill path.** Lines 3 and 117 reference `config/skills/`; that directory does not exist. The actual skills are in `.opencode/skills/{deploy-troubleshoot,env-conflict,numpy-serialization}/SKILL.md`. The "do not modify" guard therefore protects the wrong path, and the harness's canonical location is stale. | Update `AGENTS.md` to `.opencode/skills/`. If legacy support is intended, mention both and explicitly mark `config/skills/` as optional legacy. | `AGENTS.md`, all three `SKILL.md` files |
| X2 | **Major** | **`AGENTS.md` is a skill-only harness and does not govern the multi-agent setup.** It never defines the agent roster, the primary "Work Agent," the six-field invocation envelope (`symptom`, `traceback`, `paths`, `expected`, `observed`, `context`), the shared findings schema, or routing/priority among `data-pipeline`, `shape-dtype`, and `training-instability`. Each agent duplicates the contract, which is exactly why D1 exists. | Add an "Agent Harness" section defining the roster, the Work Agent's role, the six invocation fields, the shared findings envelope, and routing/sequencing. Have agents reference that section instead of duplicating the contract. | `AGENTS.md`, all four agent files |
| X3 | Minor | **The "primary Work Agent" / "Work Agent" is referenced but undefined in the repository.** `data-pipeline.md` lines 103, 123, and 128 depend on it, as do both siblings. No `work-agent.md` exists in `.opencode/agents/`. If the Work Agent is the invoking primary session agent, that is fine but undocumented. | Define the Work Agent in `AGENTS.md` (the primary agent that invokes subagents and supplies the six fields) or add a primary agent file. | `AGENTS.md`, `data-pipeline.md`, `shape-dtype.md`, `training-instability.md` |
| X4 | Minor | **Bash least-privilege is inconsistent across agents.** `training-instability.md` uses a narrow allowlist (`"*": deny` first, then `tail`/`head`/`cat`/`grep`/`awk`/`sed`/`wc`/`journalctl` as `ask`); `data-pipeline.md` and `shape-dtype.md` use blanket `bash: ask`. | Align `data-pipeline` and `shape-dtype` to command allowlists, preserving the broad-rule-first/narrow-rule-last order. | `data-pipeline.md`, `shape-dtype.md`, `training-instability.md` |
| X5 | Minor | **Findings envelope is inconsistent across diagnostic agents.** `training-instability.md` has per-finding `confidence: high | medium | low`; `shape-dtype.md` has top-level `confidence: high | low`; `data-pipeline.md` has neither. A Work Agent consuming multiple outputs must special-case confidence. | Standardize in `AGENTS.md`: either require per-finding confidence for all diagnostic agents or use top-level confidence only. | `AGENTS.md`, `data-pipeline.md`, `shape-dtype.md`, `training-instability.md` |
| X6 | Minor | **The skill harness is disconnected from the subagents.** `AGENTS.md` defines skill invocation rules for "the AI," but all four subagents set `skill: deny`. It is undocumented whether skills are for the primary Work Agent only or whether subagents should have selective access (e.g. `env-conflict` for missing `scipy`/`pandas` during data inspection). | State in `AGENTS.md` that skills are invoked by the primary Work Agent, not subagents. If a subagent should use a skill, grant `skill: ask` selectively and document the mapping. | `AGENTS.md`, all four agent files |
| X7 | Minor | **`doom_loop` is denied only in `agent-reviewer.md`.** `data-pipeline`, `shape-dtype`, and `training-instability` omit it. This is a least-privilege/consistency gap. | Add `doom_loop: deny` to all subagents, or document the default and why it is acceptable. | `data-pipeline.md`, `shape-dtype.md`, `training-instability.md`, `agent-reviewer.md` |
| X8 | Minor | **`AGENTS.md`'s numpy-serialization example is out of scope for that skill and malformed.** Lines 25–29 use `ValueError: setting an array element with a incompatible shape`; `numpy-serialization/SKILL.md` line 10 says shape errors during array assignment occur before serialization and are out of scope. | Replace with an in-scope example such as `ValueError: Object arrays cannot be loaded when allow_pickle=False`, and fix the grammar ("an incompatible shape") if a shape example is retained as a cross-reference. | `AGENTS.md`, `numpy-serialization/SKILL.md` |
| X9 | Note | **Stored prior evaluation overstates one issue and makes one inaccurate claim.** `.opencode/test/response/data-pipeline.md` rates the blanket-`bash: ask` issue as **Critical** and claims the agent has "no check for target-derived features created via preprocessing fit before split." The latter is inaccurate: section 3 (line 52) explicitly covers "Scaler fit on the full dataset instead of train-only, leaking val/test statistics into training." This review rates the bash issue **Major**, not Critical, because every command is user-confirmed and the agent is explicitly warned not to run untrusted code. | Treat the stored evaluation as context, not ground truth. Correct the overstatement and the inaccurate missing-coverage claim when reconciling. | `.opencode/test/response/data-pipeline.md`, `data-pipeline.md` |

No further cross-file findings beyond X1–X9.

---

## 6. Positive checks

The following were verified and passed:

1. **Frontmatter validity.** Valid YAML; only allowed top-level keys (`description`, `mode`, `steps`, `permission`); no `name`; no deprecated `tools`/`maxSteps`; no duplicated `prompt:` body.
2. **Correct permission shape.** Singular `permission` object keyed by tool name; `bash: ask` is a schema-valid flat action; `todowrite`, `question`, `webfetch`, and `websearch` use flat `deny` with no per-argument maps; `skill` and `external_directory` are valid keys.
3. **No rule-order conflict.** All permission entries are flat actions for distinct tools; there is no nested `bash` map that could be ordered incorrectly. (If D2 is fixed with a map, the recommended order is broad `"*": deny` first, narrow `ask` rules last.)
4. **Purpose is clear and scoped.** The agent inspects data-level problems before/during training and explicitly distinguishes itself from code-level crashes. It is distinguishable from `shape-dtype` (tensor shapes/dtypes/devices) and `training-instability` (loss/gradient/activation instability).
5. **Checks are concrete.** The seven sections cover label leakage, class imbalance, normalization/scaling, train/test distribution mismatch, corrupted/degenerate samples, split overlap, and dataloader-level issues, with recognizable examples (target-derived columns, 95/5 skew, scaler fit on full data, temporal leakage, NaN/Inf, all-black images, duplicate rows, `shuffle=False`, augmentation on val, `WeightedRandomSampler` weights).
6. **Failure Handling forbids guessing.** It instructs the agent to emit `unable_to_inspect` for missing/unreadable/unsupported datasets and to continue with other readable inputs. The example error evidence is specified.
7. **Handoff target and mapping are stated.** Findings are reported back through the output schema, with `expected`/`actual` mapped to the Work Agent's `expected`/`observed`.
8. **Integration sequencing is sensible.** Running before the Training Instability Agent is recommended when bad data may be the root cause; distribution/leakage findings are passed to the primary Work Agent because they explain train/val gaps.
9. **Example finding fields match the finding schema.** The example has `severity`, `category`, `location`, `first_observed_at`, `message`, `evidence`, `expected`, `actual`, `suggested_fix`, and `rationale`, with values consistent with the message. (It does not show the full envelope — see D12.)
10. **Cross-references resolve.** "Training Instability Agent" maps to `training-instability.md`, which exists and reciprocally references the Data Pipeline Agent. The only unresolved reference is the "primary Work Agent" (cross-file X3).
11. **No broken skill references.** The target references no skills, so there is no dangling skill link from it. All three skill folders contain `SKILL.md` files whose `name` matches the folder name.
12. **Least-privilege posture is otherwise strong.** `edit`, `task`, `todowrite`, `question`, `webfetch`, `websearch`, `skill`, and `external_directory` are denied; `external_directory: deny` limits read scope to the workspace; only `read`, `grep`, `glob`, and `list` are allowed, with `bash: ask`.
13. **Sampling guidance exists for large datasets.** Integration Notes instruct the agent to sample statistical checks rather than run them on full datasets, keeping it fast enough for pre-flight use.
14. **Non-Goals reinforce boundaries.** The agent does not retrain/re-split, does not evaluate model performance, and does not profile dataloader throughput, which reduces overlap with the Work Agent and siblings.
15. **No missing inputs in the audited scope.** The target file exists and is readable; all context files were found.
16. **Context files are structurally sound on spot-check.** Sibling agents use valid frontmatter with allowed keys and no `name`/deprecated keys; `training-instability` has the correct broad-first/narrow-last bash order; all three skills have matching names and trigger-oriented descriptions.

---

## 7. Overall verdict

The audited file is **not clean**. `/home/talha/Desktop/debugger/.opencode/agents/data-pipeline.md` is structurally sound, has valid frontmatter, a clear purpose, concrete checks, a structured output schema, and good failure handling for unreadable datasets. It remains **Needs Fix** because of two Major issues:

- **D1:** The `Inputs` domain-signal list does not match the six-field Handoff invocation contract; `paths` is essential but absent from `Inputs`, `traceback` is largely irrelevant, and `expected` is described as "not an output field" while the schema uses it as one. With `question: deny`, the agent cannot ask for missing values.
- **D2:** Blanket `bash: ask` contradicts the stated read-only inspection policy and permits write-capable commands and unsandboxed Python. Because every command is user-confirmed and the agent is warned against untrusted code, this is Major, not Critical.

The file also has **11 Minor issues** (D3–D13) and **4 Stylistic/Nitpick issues** (D14–D17), covering the `unable_to_inspect` field contract, taxonomy mapping, group-leakage duplication, the KS-test categorical caveat, missing inputs for several checks, failure-handling gaps, description/trigger completeness, `doom_loop`, missing reciprocal shape-dtype handoff, the bare-finding example, severity guidance, section order, the overstrong Purpose claim, the `steps` budget note, and the trivial `Config` section.

Cross-file, there are **2 Major issues**:

- **X1:** `AGENTS.md` points to `config/skills/` as canonical, but the actual skills are in `.opencode/skills/`; the guard protects the wrong path.
- **X2:** `AGENTS.md` does not define the agent roster, the Work Agent, the six-field handoff contract, the shared findings envelope, or routing, causing the contract drift that produced D1.

Cross-file Minors X3–X8 and Note X9 cover the undefined Work Agent, inconsistent bash least-privilege, inconsistent confidence envelopes, the disconnected skill harness, inconsistent `doom_loop`, the out-of-scope numpy example, and the stored evaluation's overstatement/inaccuracy.

The target's frontmatter is clean. The remaining work is to fix the four Major issues (D1, D2, X1, X2) and then address the Minor/Nitpick items.

---

## 8. Explicit Critical statement

**No Critical issues remain.** The blanket `bash: ask` issue (D2) is a Major least-privilege/policy defect, not a Critical one: every command requires user confirmation, the agent is explicitly instructed to restrict itself to read-only inspection, and it is warned never to run untrusted code. The file is usable, but it needs the two Major fixes (D1 input/handoff contract; D2 bash policy) before it is considered clean.
