# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Project Does

A prompt-based multi-agent workflow engine that converts source materials (short-form, web drama, novel, webtoon, real story) into Korean feature-length film screenplays. There is no application server or build system — the "engine" is Claude Code itself, reading prompt files and producing Markdown output. Python scripts handle only project scaffolding and final `.docx` conversion.

## Scripts

```bash
# Initialize a new project (creates projects/{name}/ with config.yaml and state.json)
python scripts/init_project.py <project_name>

# Convert final screenplay Markdown to .docx (requires python-docx)
pip install python-docx
python scripts/md_to_docx.py projects/<name>/output/final_screenplay.md
# Optional explicit output path:
python scripts/md_to_docx.py projects/<name>/output/final_screenplay.md output.docx
```

No build, lint, or test commands exist. The scripts are standalone utilities with no dependencies beyond the standard library and `python-docx`.

## Architecture: Prompt-Driven Agents

Claude Code acts as the **Orchestrator**, loading agent personas and step instructions from `prompts/` at runtime. There is no code routing between agents — persona switching is done by reading the appropriate `system.md` file before each step.

| Agent | Persona file | Steps |
|-------|-------------|-------|
| Analyst | `prompts/analyst/system.md` | 0, 1, 2 |
| Writer | `prompts/writer/system.md` | 3, 4, 5, 6, 7 |
| Critic | `prompts/critic/system.md` | Checkpoints A/B/C, 8 |

**Key design invariant**: Writer never evaluates its own output. Critic reviews all Writer output before human approval. This separation is enforced by reading the correct `system.md` before each step — never skip it.

## Workflow Pipeline

```
STEP 0  [Analyst]  Synopsis pre-analysis / critique
STEP 1  [Analyst]  Act structure & runtime design
STEP 2  [Analyst]  Beat sheet (15 beats, Snyder-based)
        ── Checkpoint A (prompts/critic/checkpoint_a.md) ──
STEP 3  [Writer]   Image system design
STEP 4  [Writer]   Character redesign
        ── Checkpoint B (prompts/critic/checkpoint_b.md) ──
STEP 5  [Writer]   Treatment (15–20 pages)
STEP 6  [Writer]   Scene list (70–85 scenes)
        ── Checkpoint C (prompts/critic/checkpoint_c.md) ──
STEP 7  [Writer]   First draft — split into 4 acts, then merged
STEP 8  [Critic→Writer]  Visual revision (Linda Seger process)
```

### STEP 7 Split Writing (Critical)
STEP 7 must be written in 4 separate passes, each saved to its own file, with user approval between each:
- `step_07_first_draft_act1.md` → approval → `step_07_first_draft_act2a.md` → approval → `step_07_first_draft_act2b.md` → approval → `step_07_first_draft_act3.md` → approval → seam review → `step_07_first_draft_full.md`

Each act file ends with a summary block (`## [이전 막 요약 — N막 전달용]`) carrying context to the next act. Never write all acts in a single pass.

### Checkpoint Behavior
At each checkpoint: read `prompts/critic/{checkpoint}.md`, generate a Critic review, save to `projects/{name}/output/checkpoint_{X}_review.md`, present to the user, and wait for:
- **approve** → continue to next step
- **revise** → re-run the specified step, then cascade and re-run all downstream steps up to this checkpoint
- **stop** → save state and exit

Revision cascading: if step N is revised, all steps from N+1 up to the next checkpoint must also re-run. Maximum 3 revisions per checkpoint; warn the user and offer forced continuation if exceeded.

## Project State Files

Every project lives in `projects/{name}/` (gitignored):

```
projects/{name}/
├── config.yaml        # Copied from prompts/config_schema.yaml; edit before starting
├── state.json         # Tracks current_step, per-step status/version, checkpoint status, revision_log
├── input/
│   ├── synopsis.md    # Source synopsis (or .pdf)
│   └── references/    # Optional screenwriting theory references
└── output/
    └── step_XX_*.md   # One file per step / checkpoint / act
```

`state.json` must be updated after every step: set `steps.{N}.status = "draft"`, increment `version`, set `current_step = N`. On checkpoint approval set `status = "approved"`. On workflow completion set top-level `status = "completed"`.

### Resuming a Session
1. Read `projects/{name}/state.json` → find `current_step`
2. Resume from that step

## Execution Instructions for Each Step

For any step N:
1. Read `prompts/{agent}/system.md` — adopt that agent's persona
2. Read `prompts/{agent}/step_0N_*.md` — get step instructions
3. Read all input files listed under "입력 컨텍스트" in the step prompt
4. Generate the deliverable
5. Save to `projects/{name}/output/step_0N_*.md`
6. Update `state.json`

Always read `prompts/orchestrator.md` first for the complete execution flow reference.

## Optional Reference Files (Not in Repo)

These files improve output quality but are excluded for copyright reasons:

| Path | Purpose |
|------|---------|
| `prompts/writer/step_07_examples.md` | Few-shot scene examples for first draft tone/density |
| `projects/{name}/input/references/` | Screenwriting theory docs used by Analyst/Critic |

The workflow runs correctly without them.

## Korean Screenplay Conventions

The Writer agent produces Korean-format screenplays, not Hollywood format. Key differences enforced in all output:

- **Scene count is the primary metric**, not page count (no standardized font/layout in Korean scripts)
- **90-min film**: 70–85 scenes, 55–70 pages; 1 page ≈ 1.3–1.5 min (not 1:1 like Courier 12pt)
- **Scene heading**: `S#1. 장소 / 밤` (not `INT. LOCATION - DAY`)
- **대지문** (master action): scene-level atmosphere, space, situation — immediately after scene heading
- **소지문** (sub-action): specific character action/reaction — between dialogue lines
- **Dialogue**: left-aligned with indentation (not Hollywood center-column)
- **여백의 미학**: leave interpretive space for director/actor; action lines max 3–5 lines; no dense text blocks

## Language

All screenplay output, step deliverables, and workflow communication: **Korean**. Code, configs, and technical documentation: English.
