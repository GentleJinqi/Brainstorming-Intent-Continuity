# Brainstorming Intent Continuity

[简体中文](README.zh-CN.md)

**Stable release [BIC 0.3.0](CHANGELOG.md#030---2026-12-12)**

BIC 0.3.0 targets **Superpowers 7.1.0**. It brings agreed constraints into
short tasks, keeps project design checks independent and protects older records
from accidental snapshot writes. See [upgrade instructions](#upgrade-an-existing-installation)
and [compatibility evidence](#compatibility).

Brainstorming Intent Continuity (BIC) is an explicit companion Codex Skill for
[Superpowers](https://github.com/obra/superpowers) Brainstorming.

It preserves the load-bearing meaning developed during a Brainstorming
discussion—approved decisions, rejected directions, rationale, observable
proof, and important edge cases—without copying the whole conversation or
requiring the discussion to continue into a spec or implementation plan.

**BIC works alongside the native Superpowers / Brainstorming workflow as an add-on companion.**

It does not take over exploration, design, approvals, or spec generation when applicable,
or introduce extra workflow stages or approval gates. It supplies agreed intent and
rationale as reference for subsequent design and execution, helping reduce omissions
and task drift.

BIC is community-maintained. It does not bundle, fork, or modify Superpowers,
and it is not an official Superpowers component.

BIC is optional. For short tasks, or when native project materials already
preserve the needed intent and reasons, you can proceed without enabling it.
Existing BIC records can still be read as references without starting a new
record-writing session.

## Why this exists

Brainstorming is deliberately exploratory. A useful design may emerge through
repetition, revisions, rejected alternatives, counterexamples, and gradual
clarification.

When that discussion later becomes a summary, handoff, spec, plan,
implementation task, or review, some of its most important meaning can
disappear:

- the decision remains, but its rationale is lost;
- a rejected direction becomes plausible again;
- a concrete behavior is compressed into an ambiguous label;
- an edge case never reaches implementation or verification;
- a long task or context compaction weakens earlier alignment;
- the Brainstorming discussion never reaches a spec or plan at all.

BIC adds a small, project-owned continuity record at meaningful semantic
changes. It is neither a second development workflow nor a transcript archive.

## The core model

BIC separates three kinds of information:

| Layer | Where it lives | Meaning |
| --- | --- | --- |
| Exploration | Chat | Alternatives, drafts, repetition, and unfinished reasoning |
| Current intent | `current.md` | The operative goal, decisions, prohibitions, rationale, proof, edge cases, and open questions |
| Intent history | `history.md` | Rejected or superseded directions, reasons, turning points, and material counterexamples |

An ordinary intent record has an active pair of Markdown files and two
synchronized Mermaid projections:

- `current.md` contains the **Current Intent Map**;
- `history.md` contains the **Evolution Map**.

The written sections are always the semantic authority. Mermaid diagrams are
visual projections that make the same structure easier to inspect.

The Codex agent controlling the current root task (the root controller) is
responsible for keeping each projection semantically synchronized with the
text. `bic.py` validates the required structure and fenced blocks, not the
meaning of a diagram.

A useful rule of thumb is:

> If changing this meaning later would reasonably make the result feel
> different from what was agreed during Brainstorming, it belongs in the
> continuity record.

## Installation

Superpowers must be installed separately.

Add this repository as a Codex plugin marketplace:

```bash
codex plugin marketplace add GentleJinqi/Brainstorming-Intent-Continuity
```

Install the plugin:

```bash
codex plugin add brainstorming-intent-continuity@gentlejinqi-bic
```

Start a new Codex task after installation so the Skill is available in the new
task context.

The plugin switch in the Codex app controls whether BIC is available; it does
not run BIC automatically. After changing the switch, use a new task for a
clear activation boundary.

To uninstall it:

```bash
codex plugin remove brainstorming-intent-continuity@gentlejinqi-bic
```

Uninstalling the plugin does not delete `.brainstorming-intent/` records that
already belong to your projects.

### Upgrade an existing installation

**Using schema 1 with 0.2.3?** Avoid `commit-snapshot` until an authorized
[explicit migration](#explicit-schema-1-migration). The older command can change
the pending flag and commit an unmigrated registry.

Existing schema 2 projects need no migration. Schema 1 writes still require
explicit project migration authority; upgrading the plugin does not migrate
records. See [CHANGELOG.md](CHANGELOG.md) for the complete changes and limits.

If Codex has no `gentlejinqi-bic` marketplace configured, follow the
[installation steps](#installation) first, then skip to the version check below.

To upgrade from an earlier BIC version, first refresh the configured marketplace:

```bash
codex plugin marketplace upgrade gentlejinqi-bic
```

If the refresh fails, stop and keep the installed version. After a successful
refresh, check the installed version and whether the plugin is enabled.

```bash
codex plugin list --marketplace gentlejinqi-bic --json
```

Find `brainstorming-intent-continuity@gentlejinqi-bic` in the result.

- If `0.3.0` is installed, skip reinstallation. If disabled, enable it in
  Codex and check again.
- If the marketplace offers BIC but it is not installed, use the plugin add
  command in [Installation](#installation).
- **Only reinstall if an older version is still installed** and you have
  verified that the refreshed marketplace comes from
  [GentleJinqi/Brainstorming-Intent-Continuity](https://github.com/GentleJinqi/Brainstorming-Intent-Continuity)
  and offers `0.3.0`. If you cannot confirm the source and version, keep the
  current installation.

```bash
codex plugin remove brainstorming-intent-continuity@gentlejinqi-bic
codex plugin add brainstorming-intent-continuity@gentlejinqi-bic
```

After any installation, repeat the version check above. Confirm that BIC
`0.3.0` is installed and enabled before using it.

Start a new Codex task after upgrading. To use BIC,
[explicitly invoke both Skills](#start-a-continuity-enabled-brainstorming-task)
and check the pairing status. Opening a task alone leaves BIC inactive.
Updating the plugin does not delete project-owned
`.brainstorming-intent/` records.

## Start a continuity-enabled Brainstorming task

Explicitly invoke both Skills once at the beginning of a root Brainstorming
task, or when explicitly restarting that root Brainstorming flow:

```text
$superpowers:brainstorming
$brainstorming-intent-continuity:brainstorming-intent-continuity
```

Codex namespaces a plugin-contributed Skill as `plugin-name:skill-name`. In
this package, both names are `brainstorming-intent-continuity`, so the repeated
name is intentional.

When both Skills are structurally loaded and the activation turn handles no
semantic event, the acknowledgement is:

```text
BIC armed — explicit session mode; no project record exists until a semantic event.
```

If the activation turn also handles a semantic event, process it under the
existing authority and give one truthful combined activation/update receipt at
the end, reflecting the actual outcome and record state. Do not first emit a
separate armed receipt or use no-record wording after a record has been created.

If Codex loads BIC but omits Superpowers Brainstorming, BIC fails closed and asks
you to invoke `$superpowers:brainstorming` in the next turn. If BIC itself was
not structurally loaded, invoke the plugin-qualified BIC Skill in the next turn.
Skill loading alone creates no project state. Activation-dependent work can
continue when both Skills are actually structurally loaded and existing
authority permits it; the visible receipt reports that state, does not establish
activation, and is not a prerequisite for continuing the work.

A partial activation pauses dependent Brainstorming/BIC work and leaves its
semantic content unrecorded. Independent authorized work can continue in the
same turn. Once the missing Skill is loaded, continuity is forward-only from
that turn. To recover meaning
from an older task or the partial turn, first present a brief controlled
bootstrap reconstruction and apply it only after the user explicitly confirms
it; never treat task history as an automatic backfill source.

Before presenting that controlled bootstrap reconstruction, inspect any
applicable native project authority and reconcile the reconstruction to it.
Native authority controls project state, source routing, lifecycle, evidence,
permissions and write eligibility, and handoff ownership over recovered Task
history and BIC defaults; BIC never overrides it. Do not apply where that
authority forbids the record or write; obtain user confirmation only after
reconciliation.

Once per continuous root discussion is enough. Repeating the pair within that
discussion resumes the same armed candidate or exact record; it must not create
a duplicate intent record.

Invoking Superpowers Brainstorming without BIC does not start BIC record
keeping; native specs, plans, and ledgers remain available. BIC is not activated
by quoted Skill names, pasted documentation, prompt-text matching, or implicit
hooks.

## How the workflow behaves

[Superpowers 7.1.0](https://github.com/obra/superpowers/blob/v7.1.0/skills/brainstorming/SKILL.md)
decides how much design and planning a task needs. With BIC enabled,
the root controller considers associated intent **before the first question,
judgment or action that depends on it**, even on a direct path. Use the agreed
current and history files or the specified saved version, with applicable
corrections. Reuse the exact text already in context. Without an association,
do not search for a similar record.

| What the user sees or authorizes | What follows |
| --- | --- |
| A clear task or a standalone one-file tool with obvious defaults | Proceed directly where allowed. Explain defaults. A significant choice still needs attention. |
| An explicit request to brainstorm with important questions open | Leave those choices to the user. Selecting a direction alone leaves the design open. |
| The actual edit shown in full and approved | Apply that edit without an extra spec or plan. Reassess any expansion. |
| A complete short design in the first reply, approved as shown | Write it as approved and go to planning. Skip the project builder check. |
| A throwaway experiment | Permission covers the experiment. Keeping the output requires a new request. |
| A request to skip questions | Continue authorized work within the existing scope. Leave an open round open. |

Planning, execution logs and approvals stay in the native workflow. BIC
supplies agreed input and records material changes alongside it.

```mermaid
flowchart TD
    subgraph Native["Native workflow"]
        A["Superpowers Brainstorming<br/>Clarify choices or act directly"]
        B["Same native SPEC<br/>Short design or project design"]
        C["Planning and execution<br/>as applicable and authorized"]
        D["Deliver the authorized change<br/>without adding a SPEC"]
        A -->|"When a SPEC is needed"| B
        B --> C
        A -->|"No SPEC needed"| D
    end

    subgraph BIC["BIC · continuity reference"]
        R["current.md · effective intent<br/>history.md · reasons and revisions,<br/>including rejected directions<br/>Agreed saved input<br/>(when applicable)"]
    end

    R -.->|"Consider agreed input<br/>before first use"| A
    R -.->|"Consider agreed input<br/>in the same design"| B
    A -.->|"Material intent changes:<br/>root updates current/history"| R
```

Solid arrows show native progression. Dashed arrows show reference or record
updates, not stages or approval gates. The root must actually consider agreed,
applicable BIC intent and rationale in native exploration and design, and express
relevant requirements in the same spec when one is needed. This does not require
rereading the full history or writing a revision at every step. Authorized intent
changes update current/history before dependent work. BIC's round-ending
confirmation does not gate already authorized native work.

Arming alone writes nothing. Ordinary exploration does not create a durable BIC
record; authorized native drafts can still be written inside the project.

While BIC is armed, the root controller creates a record lazily only when it
identifies and applies the first load-bearing semantic event, such as:

- an outcome-changing approval or rejection;
- a revision or supersession of an earlier direction;
- an accepted material non-goal, counterexample, or edge case;
- a material open question being created or resolved.

The root controller identifies the semantic delta and uses existing user
authority when it is already clear. It asks once only when the meaning is
materially ambiguous. The deterministic helper script validates and writes the
supplied record; it never interprets or summarizes the conversation itself.

Distinguish user decisions from defaults, the controller's interpretations
and a reader's questions. Preserve meaningful unknowns. A user correction
replaces the superseded direction in current intent. Keep its rationale in
history when useful. Invoking a Skill, switching methods, dispatching an
agent or anticipating compaction alone changes no intent.

Every user-facing turn that actually uses BIC includes one short, truthful status,
normally at the end. The first armed/not-armed receipt or an update receipt counts;
progress messages do not each need another status. A continuing turn with no
record change can say: `BIC active — no record update this turn.` Paused, ended,
reference-only, partial, or uncertain use must report that actual state instead
of claiming active recording. Reading an ended record does not rearm it.

Keep a standalone visual invitation separate. Give the status separately
in that turn or, if only one message is possible, combine it with the current
state in the next allowed reply. Use the user's written feedback. A click
alone grants no approval. For an accepted visual companion, pass the consuming
project root as `--project-dir`.

After a successful update, merge the status with the returned record/revision,
a one-sentence semantic delta, and the actual validation and `commit_pending`
state. The first creation also reports both exact record paths once; later
updates do not repeat the record body unless requested or handed off. Showing a
status is not a semantic event: it triggers no read, status command, write,
validation, save, binding, repeated Skill invocation, or ending question. Reuse
the known session state; the visible receipt does not itself prove activation.

## One result, one round

One record ID follows one deliverable discussion result, not an entire product,
Codex task, topic word, or file length. Refinements of the same result keep its
ID across tasks when writer ownership is handed off. An independent result gets
its own ID after a qualifying semantic event; this does not end the earlier round.

When the whole agreed result reaches its review point and questions are
allowed, the root explicitly asks whether its agreed questions are sufficiently answered and
whether the result may be delivered and the round ended, then obtains the user's
affirmative answer. A message, revision, local approval, or intermediate artifact
does not by itself establish that endpoint. If a spec is part of the agreed result, finish that work
before proposing completion; discussion-only results can end without a spec or
plan. Thanks, silence, a task switch, a spec, or a revision count cannot replace
explicit ending confirmation.

Missing ending confirmation keeps the round open; it does not by itself prohibit
asking at that review point. Record the absence as a state, not an invented
prohibition in BIC or native materials. Preserve actual user deferrals, pauses,
and stops. While a request to skip questions holds, defer the ending question.
The request itself leaves the round's state unchanged.

An `end` update records that confirmation as a new revision and saves its original
version in the same publication. Ending grants no successor authority. An open
BIC round does not block already authorized native discussion, drafting, review,
planning, or execution, subject to actual dependencies and permissions. One
native approval question may also request ending confirmation when both concern
the same complete result. If the user asks to continue or defer ending, continue
the relevant work; do not repeat the ending question on every turn. Ask again at
the user's requested point or after substantive progress to the complete result.

An explicit pause, cancellation, or end stops the corresponding discussion work.
Pause preserves an unfinished result; cancellation and replacement record their
own facts, including the successor relationship for replacement. Inactivity
implies none of them. Downstream reading or implementation does not reopen a
round. Repair execution that missed an unchanged approved design. Reopen an
ended commitment only for a concrete substantive defect, identifying the original
promise and affected scope, preserving the confirmed version and unaffected
conclusions, and obtaining ending confirmation again after revision.

## Project-owned record layout

The first successful record update creates:

```text
.brainstorming-intent/
├── manifest.json
└── records/BIC-0001/slots/a/
    ├── current.md
    └── history.md
```

`manifest.json` selects the active pair and tracks stable IDs, revisions, round
facts, saved versions, registered parts and corrections, and pending Git state.
It does not store a transcript. Later updates alternate at most two working
slots (`a` and `b`); the inactive slot is not a saved historical version.

Only when needed, the registry adds `versions/BIC-0001/rN/` for saved original
current/history and their descriptor, `parts/BIC-0001/DIGEST.md` for archived
history or effective topics, and `session-bindings.json` for session association.
Ordinary revisions do not create per-revision copies or empty archive indexes.
The writer publishes one complete revision through the manifest under a project
lock; readers obtain matching identity and bodies under the same shared lock.

All generated drafts, temporary output, records, parts, saved versions, and
bindings belong inside the project using BIC. Declare that location before
generating files, use its `.tmp/` for temporary work, and pass this boundary to
authorized delegates and tools. Resolved paths must remain inside the project.
The fixed Markdown headings, complete CLI and JSON contracts are in
[record-format.md](plugins/brainstorming-intent-continuity/skills/brainstorming-intent-continuity/references/record-format.md).
For an ordinary update, read its fixed Markdown and applicable CLI/JSON sections;
consult lifecycle, parts/corrections, binding/snapshot, migration, or helper
details only when the operation needs them. Already available exact content
does not need another read merely because a phase changes.

## Two files, two maps

The following example is synthetic and contains no real project data.

### Current Intent Map

Suppose a team is designing daily digest notifications. The operative record
says that notifications are opt-in, delivered once per day by email, and
scheduled using a user-selected local time.

Its `current.md` projection could be:

```mermaid
flowchart TD
    G["Goal: useful daily digest notifications"]
    D1["Approved: opt-in only"]
    D2["Approved: one email per day"]
    D3["Approved: user-selected local delivery time"]
    P1["Must not: enable notifications by default"]
    P2["Must not: send real-time push notifications"]
    V1["Proof: new accounts default to off"]
    V2["Proof: timezone integration test"]
    E1["Edge case: daylight-saving transition"]

    G --> D1
    G --> D2
    G --> D3
    D1 --> P1
    D2 --> P2
    D1 --> V1
    D3 --> V2
    D3 --> E1
```

Only operative meaning belongs in `current.md`. When a decision is
superseded, replace its obsolete operative wording and repair any affected
passages in the native spec during the same writing or review. Appending a new
decision while leaving contradictory old instructions is insufficient. Routine
execution status stays in native task state unless it changes agreed intent or
an identified consumer needs it in the record.

### Evolution Map

Rejected and superseded meaning moves to `history.md` together with the reason
it changed.

The corresponding history projection could be:

```mermaid
flowchart LR
    A["Default-on real-time push"]
    B["Opt-in daily email at a fixed UTC time"]
    C["Opt-in daily email at a user-selected local time"]

    A -->|"rejected: intrusive and noisy"| B
    B -->|"refined: fixed UTC caused confusing delivery times"| C
```

This preserves the load-bearing evolution without making obsolete text compete
with the current design.

## Continuing without a spec or plan

BIC does not require Brainstorming to produce a design spec, implementation
plan, or code change.

A discussion may remain entirely within Brainstorming. Its continuity record
can still be revised as important meaning changes, recovered in a later task
through an exact pointer, or inspected as the current understanding of the
intent.

When a specific revision becomes a durable spec or handoff input, save the
original bodies and their necessary topic/history dependencies with
`save-version`, reusing an identical saved version. This does not increment the
semantic revision or end the round. Continued reading in the same context needs
no new copy. An `end` update saves its new confirmed revision automatically.

A handoff identifies the project, stable ID, revision, and actual returned paths,
and states whether it requests current effective content or a saved original.
For example, after successful preservation:

```text
BIC saved pointer: <project> | BIC-0001 rev 3
current: <project>/.brainstorming-intent/versions/BIC-0001/r3/current.md
history: <project>/.brainstorming-intent/versions/BIC-0001/r3/history.md
```

Use paths returned by successful apply/preservation, never guessed paths or a
new handoff summary in place of the originals. A saved version preserves the
then-current grounds; it does not override later user authority or automatically
update or reapprove a spec.

## Supplement the same native design

**Write for someone who was absent.** Combine the conversation, project
facts and agreed BIC input. Write the requirements, tradeoffs, limits and
observable results in the design itself. Keep rejected directions historical.
A later revision that only records ending leaves the design valid. A changed
requirement calls for repair and verification of the affected work.

**Project builder check.** Give a fresh reader only the design and native
check instructions. Withhold BIC pointers, discussion and answers. Ask them
to judge the text without following links. If no fresh reader is available,
use the native self-check and disclose the limitation.

For example, “importing the same file again changes nothing” still leaves a
question. What if two rows in one file disagree? The root checks the original
decision and adds the answer directly to the design. In this example, reject
the whole file and report both line numbers because row order is unreliable.
That repair alone needs no new intent revision or repeat question. Identify
minor decisions the controller made. Group genuinely open choices that affect
the result into the native question round, then present the design for approval.

**Handoff and execution.** Give an authorized recipient who needs the original
grounds the exact pointer, reading scope and relevant corrections. Respect
restricted review and re-review inputs. Existing briefs and protocols keep
their authority. Planning uses the same approved design. Put shared obligations
in the plan header's `Global Constraints` and concrete values, exceptions and
assertions in the task that needs them. A phase introduction or `Review Focus`
alone cannot assign work. The controller runs closing checks before final
review. Compare the accepted conditions with observable behavior. Correct
specific gaps without invalidating approved plans merely because of an upgrade.

A cached brief or execution log cannot substitute for the original or transfer
writer ownership. Changing worktrees preserves the required project, record ID
and revision.

If an agreed input is unavailable, name the exact missing project/record/revision
or file and recover it from its explicit original source or known exact copies.
An exact version already present in context suffices; a later revision, summary,
or reconstruction does not. Do not guess another association or repeat exhausted
searches without a new lead. Carry registered later corrections with old content.
If recovery fails and no decision covers this incident, explain the omission and
its unknown impact. When questions are allowed, ask once whether the user
accepts proceeding without that input. Otherwise report the dependent work
as unresolved. Continue independent work. Never claim the missing input was used.
An accepted omission applies only to that incident; visible conversation alone
does not establish that unread material is dispensable.

## Validate a published revision

After `apply`, use its returned record ID and revision for a focused persisted
result check:

```text
validate --project PROJECT --record-id ID --current-only --expected-revision N
```

Both the ID and expected revision are required. The command rejects an advanced
revision and checks the current bodies, registered parts and corrections, plus
the saved copy of this same revision when one exists. It leaves unrelated older
saved versions and other records' bodies unread. Manifest metadata still receives
its shared integrity checks. The receipt states `validation_scope: current`;
it does not certify the whole registry.

`validate --project PROJECT [--record-id ID]` retains the full integrity audit,
including saved versions, and `commit-snapshot` still validates the complete
registered snapshot. A failure in unrelated historical material is reported in
that scope; it does not by itself invalidate a separately verified current result.

## Read, preserve, and associate an input

Resolve `BIC_SKILL_DIR` from the runtime-supplied Skill path, rather than assuming
the target project contains plugin source. Replace the example project, record,
revision and session with the exact known values. These examples assume an
enrolled schema 2 project with `BIC-0001` currently at revision 3:

```bash
BIC_SKILL_MD="/absolute/path/supplied-by-the-runtime/SKILL.md"
BIC_SKILL_DIR="$(cd "$(dirname "$BIC_SKILL_MD")" && pwd -P)"
BIC_PROJECT="/absolute/path/to/your-project"
python3 "${BIC_SKILL_DIR}/scripts/bic.py" read --project "$BIC_PROJECT" --record-id BIC-0001 --current
python3 "${BIC_SKILL_DIR}/scripts/bic.py" save-version --project "$BIC_PROJECT" --record-id BIC-0001 --revision 3
python3 "${BIC_SKILL_DIR}/scripts/bic.py" read --project "$BIC_PROJECT" --record-id BIC-0001 --revision 3
python3 "${BIC_SKILL_DIR}/scripts/bic.py" bind --project "$BIC_PROJECT" --session-id SESSION --record-id BIC-0001 --expected-revision 3
python3 "${BIC_SKILL_DIR}/scripts/bic.py" bind --project "$BIC_PROJECT" --session-id SESSION --lookup
```

`read --current` returns the effective revision. `read --revision N` prefers its
saved version; if unsaved but exactly current, it returns `source_kind: current`,
whose mutable paths are not durable references. Unavailable older revisions
return `version_unavailable`, never a newer substitute.

Setting a binding saves the expected **current** revision and registers its exact
saved paths inside `.brainstorming-intent/session-bindings.json`. If current has
advanced, setting it with the old expected revision returns `revision_conflict`.
An existing binding lookup and `read --revision N` can still resolve the old saved
input. Lookup is read-only, does not arm BIC, and grants no semantic write ownership.

For unusually long unfinished rounds, archive whole historical events with stable
entries for their scope, conditions and location. Deduplicate effective content
first; when needed, group it into actual topic bodies while current retains global
constraints and navigation covering every effective topic. Effective topic bodies
remain requirements. Neither size nor revision count ends a round or changes its ID.
Ordinary reads include effective topics and history navigation, not all archived
bodies. Add `--event E1` to either read mode to obtain a relevant old event and its
registered later corrections, distinguished by original/view/source revision.
Expand related history when the entry does not settle relevance. Keep original
events intact and distinguish later supersession from `recording_error`; an
offline old file cannot establish the absence of later corrections.

## Updates and conflict handling

Each successful update advances the record revision.

Reuse the exact project, record ID, and revision established by the last
successful operation. Use `status` for first lookup, missing state, or a concrete
conflict, not as a ritual before every update or visible receipt. This preserves
the expected-revision check and the focused post-apply validation described above.

The writer uses an expected-revision check. If the record has changed since it
was read, the update fails closed so the controller must re-read the current
authority. It does not silently overwrite newer meaning.

Unsupported schema versions enter a read-only compatibility hold rather than
being migrated silently.

### Explicit schema 1 migration

BIC 0.2.3 and 0.3.0 can read and validate schema 1. BIC `0.3.0` also
rejects `commit-snapshot` on a valid schema 1 registry with `migration_required`
(exit 2), regardless of the pending flag. It leaves the records, Git index and
HEAD unchanged. Obtain project-specific migration permission before running
the following with the helper and project variables above.

```bash
python3 "${BIC_SKILL_DIR}/scripts/bic.py" migrate --project "$BIC_PROJECT" --expected-schema 1
```

Migration preserves record IDs, revision numbers, current/history original bytes,
and pending flags. It records ending state as `unknown`, not inferred completion,
and does not invent unsaved historical versions. Original content moves into the
schema 2 working layout; use returned paths. The old schema 1 writer rejects
schema 2 in read-only `compatibility_hold`, so do not send a migrated project
back to an old writer for updates.

Old `bind --plugin-data ...` calls return `binding_migration_required` with the
project-local command guidance; they do not silently read, move, or alter old
external binding files. Re-establish a binding with an explicit project, session,
record and expected current revision. No other project is traversed or migrated.

## Git behavior

Applying a record update never invokes Git automatically.

The update changes only `.brainstorming-intent/` and reports
`commit_pending`. Depending on project policy, those durable records may remain
as project-owned working-tree changes.

A complete registry snapshot may be committed only through the explicit
`commit-snapshot` operation and only when commit authority has been granted.
That operation covers the manifest, every active record, saved descriptors and
their dependencies, and correction material together while preserving unrelated
staged and modified files. It excludes inactive working slots, temporary files,
and session runtime state. If a complete snapshot is not authorized, successful
record work remains `commit_pending`.

BIC reports the state of BIC-owned paths only. It never claims that the entire
worktree is clean.

## Privacy and project ownership

Before removing a worktree, check for unique records, saved versions,
session bindings and drafts still needed there, including ignored files.
Keep the worktree until their disposition is clear. Cleanup grants no
authority to move, commit or delete them. Omit private paths, record text
and session identifiers from public reports and review notes.

BIC stores the selected design meaning in the project that uses it. Those
records may contain information about that project and may later be committed
or pushed under the project's own rules. Inspect them before sharing a
repository publicly.

Optional session recovery writes `.brainstorming-intent/session-bindings.json`
inside the project. It stores the session ID, absolute project/saved-body paths,
record ID, and revision; it does not store design text or a transcript. BIC
snapshots exclude this runtime file. Absolute paths can reveal usernames or
project names, so inspect other sharing mechanisms separately.

This repository contains only product source, package metadata, public
documentation, synthetic examples, and tests. It does not include user
transcripts, project records, telemetry, hooks, or a network service. This
statement describes the plugin package, not the broader privacy behavior of
Codex or third-party tools in a user's environment.

## What BIC does not do

BIC does not:

- activate automatically whenever the word “brainstorming” appears;
- modify or replace Superpowers Brainstorming;
- save every message or preserve a complete transcript;
- treat every idea or wording change as a durable decision;
- make the helper script decide what the user meant;
- require a spec, plan, task decomposition, or implementation phase;
- create project files merely because compaction or handoff may happen;
- commit project files without explicit authority;
- guarantee that every nuance will be captured without inspection or
  correction.

The root controller remains responsible for semantic judgment. Users can
inspect and correct the Markdown authority whenever its meaning is incomplete
or inaccurate.

## Compatibility

### BIC 0.3.0 with Superpowers 7.1.0

BIC 0.3.0 keeps schema 2, the existing CLI and the writer version
convention. Schema 2 projects need no migration. Current-only validation
still checks the selected revision and its dependencies. Use full validation
to audit the registry.

All 104 automated checks passed, including schema 1 snapshot refusal with
either pending flag value, explicit migration and the bilingual CLI examples.
Two isolated Codex tasks explicitly selected the project-local candidate
and Superpowers 7.1.0. One reported both Skills active, described independent
review and created no record. The other used a saved decision and a history-only
constraint without changing the ended record. Separate reader exercises
simulated design review and short tasks. In a two-task example, both native
brief commands carried the shared constraints and delivered the assertion to
the responsible task. These checks cover specific cases. Verify the released
plugin and its loading in a fresh task after upgrading.

### Earlier releases

The final `0.2.3` instruction revision passed 99 mechanical tests (29 CLI,
46 schema 2, 9 package and 15 validation-scope tests). This count covers
automated checks only.

Historical validation with Superpowers `6.4.1` included targeted lifecycle and
native-execution cases and nine synthetic cases in real project environments.
The earlier candidate's probe-approval failure, its targeted final-revision
follow-up, and the limits of those observations are retained in the
[0.2.3 notes](CHANGELOG.md#023---2026-09-23). The earlier cases were not all rerun
on the final instruction revision. These observations do not establish universal
compatibility, general thinking-quality gains, or net-efficiency gains.

An incremental source review for Superpowers `6.4.2` identified no required
change to BIC `0.2.3`. Its writing-plans update emphasizes exact interfaces,
values, test assertions, and checkable steps, leaving ordinary implementation
bodies to the implementer; native self-review and plan approval remain unchanged. A synthetic
plan-only comparison with and without BIC preserved the approved conditions,
rejected directions, and rationale in both plans. This case showed no added
semantic benefit from BIC. The plan-only result does not establish implementation
correctness, downstream consumption, universal compatibility, or net-efficiency
gains.

A separate local SDD execution of the BIC plan preserved the shared test
conditions in the resulting implementation, kept the ended BIC input unchanged,
and completed without an extra BIC approval gate. Independent API and CLI checks
passed for 11 literal examples at each interface. These synthetic observations
do not establish production or all-project compatibility, a general quality
advantage, or the exact contents of every worker's dispatched input.

For historical compatibility, release `0.1.4` was verified on Linux with
Superpowers `6.3.0` and Codex CLI `0.149.1`. The deterministic writer requires
Python `3.9+` and POSIX file locking. Native Windows is not currently supported;
macOS has not yet been verified.

See [CHANGELOG.md](CHANGELOG.md) for release notes and
[GitHub Releases](https://github.com/GentleJinqi/Brainstorming-Intent-Continuity/releases)
for published versions.

Superpowers is an independent dependency and is not included in this
repository. Future Superpowers or Codex changes may require a compatibility
review before support is claimed.

## Contributing and feedback

Use [GitHub Issues](https://github.com/GentleJinqi/Brainstorming-Intent-Continuity/issues)
for bug reports, compatibility findings, and feature proposals.

Before posting an example, remove project names, private paths, prompts,
credentials, and other sensitive content.

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidance.

## License

[MIT](LICENSE)
