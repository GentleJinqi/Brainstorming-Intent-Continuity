---
name: brainstorming-intent-continuity
description: Use when explicitly starting or restarting a root Superpowers Brainstorming session with BIC to preserve approved intent across context changes and handoffs.
---

# Brainstorming Intent Continuity

Preserve load-bearing user-approved meaning in a project record. This is an
explicit companion to Superpowers Brainstorming, not a replacement workflow or
transcript archive. The current root/controller is the sole semantic writer;
`scripts/bic.py` performs deterministic mechanics only.

## Arm one root session explicitly

Use the paired contract once when a root Brainstorming session starts or is
explicitly restarted:

```text
$superpowers:brainstorming
$brainstorming-intent-continuity:brainstorming-intent-continuity
```

Choose the activation receipt from structured Skill evidence in the current
task context, never from the names appearing in prompt text. Count a Skill as
present only when the current task context contains its full runtime `<skill>`
payload (name, path, and body). A catalog entry, plugin toggle or listing, or
prompt mention is not activation evidence:

- If the runtime has supplied both this Skill and the structured
  `superpowers:brainstorming` Skill, the session is armed. With no semantic
  event, reply `BIC armed — explicit session mode; no project record exists
  until a semantic event.` If this activation turn also handles a semantic
  event, give one combined activation/update receipt at the end, describing
  the actual outcome and record state; do not first emit a separate armed
  receipt or carry the no-record wording into an already-created record.
- If this Skill is present but structured `superpowers:brainstorming` is
  absent, reply `BIC not armed — Superpowers Brainstorming was not structurally
  loaded; invoke $superpowers:brainstorming in the next turn.` Do not create,
  update, or bind a record. Pause the Brainstorming/BIC work that depends on
  activation; do not interpret its partial-turn semantic content. Continue
  authorized work that is independent of activation in the same turn.
  Once that Skill is structurally supplied in the same task, give the armed
  receipt without creating project state. Continuity is forward-only from that
  turn. Do not backfill pre-activation or partial-turn content unless the user
  explicitly confirms a brief controlled bootstrap reconstruction.

Before presenting a controlled bootstrap reconstruction, inspect any applicable
native project authority and reconcile the reconstruction to it. Native
authority controls project state, source routing, lifecycle, evidence,
permissions and write eligibility, and handoff ownership over recovered Task
history and BIC defaults; BIC never overrides it. Do not apply where that
authority forbids the record or write; obtain user confirmation only after
reconciliation.

Arming itself writes nothing. Superpowers Brainstorming alone is intentional
no-continuity mode. Do not arm from a quoted Skill name, a negated request,
fenced/pasted documentation, or a prompt-string match.

On a repeat within the same root discussion, resume its armed candidate or
exact record and say so; never create a second one because of the repeat.

## Show the actual state once per user turn

Every user-facing turn that uses the armed session or its BIC input includes
one brief, truthful status in the user's language, normally at the end. The
initial armed/not-armed receipt or a successful update receipt satisfies this;
merge receipts instead of repeating them in each progress message. Continued
use in the same discussion does not require another Skill invocation.

Keep a native standalone message such as a visual invitation on its own.
Give the receipt separately in that turn. If the interface only allows one
message, preserve the invitation and combine the deferred and current states
in the next permitted reply. Never create a turn just for a receipt.

With no record change, say `BIC is in use — no record update this turn.` Before
the first semantic event, make clear that no project record exists. After a
pause, cancellation, or ending, name that actual state; downstream use may say
`BIC reference in use — confirmed round remains ended.` Reading a confirmed
version does not reactivate it. If activation or state cannot be established,
say so; merely discussing or inspecting BIC is not active use.

Use valid state already in context. The visible receipt is not a semantic
event and triggers no status/read/apply/validate/save/bind call, file creation,
or ending question. Recover genuinely missing state under the existing exact
input rules; do not perform mechanical work just to print the receipt.

## Separate the three semantic layers

| Layer | Rule |
| --- | --- |
| Exploration | Alternatives, drafts, and repeated wording do not create durable BIC state. Authorized native drafts may be written inside the consuming project. |
| Controller semantic delta | The root identifies a load-bearing proposed change and obtains user authority where needed. Subagents are read-only unless separately granted a disjoint write. |
| Durable BIC authority | After a qualifying event, the root writes current/history and passes their exact pointer onward. |

Qualifying events are an outcome-changing approval or rejection, a revision or
supersession, an accepted material non-goal/counterexample/edge case, or a
material open question created or resolved. The first event creates state
lazily; later events update it. Never write because compaction may happen, an
agent was dispatched, a method changed, or a Skill was invoked.

Distinguish the user's decisions from the controller's interpretation,
defaults, playback, and a reviewer's questions. None of those alone is an
approval. Keep a genuinely material unknown open until resolved. For visual
feedback, use the user's words as primary evidence. A click alone grants
no approval.

## Maintain one deliverable round

One ID identifies one agreed Brainstorming result that can be delivered and
ended, not a whole product, Task, topic word, or file length. Continue the same
ID while refining that result, including across Tasks with an authorized
writer handoff. Use a new ID for an independent result; it does not imply that
the earlier round completed, was cancelled, or ended. Resolve identity from the
agreed result; ask once only if ambiguity materially changes outcome or ownership.

When the whole agreed result reaches its applicable review point and questions
are allowed, explicitly ask. Missing ending confirmation keeps the round open
but does not itself prohibit asking. Honor an actual deferral, pause or stop.
If the user opts out of questions, continue authorized work without asking
to end while that instruction holds. Opting out neither ends nor cancels a
round. A required written design is part of the result. Local agreement or
an intermediate artifact is insufficient.

> Have the questions agreed for this round been sufficiently answered? Do you
> confirm that these results can be delivered and this Brainstorming/BIC round ended?

Use the user's language; no fixed wording is required. Close only after an
affirmative answer explicitly addressing the whole round's ending. Local design approval,
thanks, praise, silence, a Task switch, a high revision number, a spec, or an
assistant final is not that confirmation. This applies to discussion-only
results too; a spec or plan is not required to end. Material questions need
answers or an explicit disposition compatible with the accepted result, not a
new checklist or review process. If the user continues the discussion or
defers ending, continue the agreed work and ask again at the user's stated
point or after substantive progress brings the whole result to review; do not
repeat the same ending question every turn.

If a native approval already covers the same complete result, one question may
explicitly request both that approval and the round-ending confirmation. Do not
expand a local approval into whole-round confirmation. Ending grants no
implementation, publication, or other successor authority and replaces no
native approval. Keeping BIC open does not block independently authorized
native discussion, drafting, review, planning, or execution; their actual
dependencies and permissions still apply. An explicit pause, cancellation, or
stop ends the corresponding work as instructed.

Submit the user's ending confirmation as a semantic revision with the
`round.action=end` update described in
[lifecycle updates](references/record-format.md#lifecycle-updates-and-preservation).
The writer publishes that revision together with its saved original version.
Stop adding ordinary implementation logs to the ended round.

| Situation | Record behavior |
| --- | --- |
| Paused | Preserve the unfinished result for continuation. |
| Cancelled | Record that the result is no longer pursued. |
| Replaced | Record the old result's replacement and its relationship to the new result. |
| No further activity | Infer none of these states; no timers or repeated status writes. |
| Downstream reading, planning, or implementation | Consume the result without reopening it. |
| Implementation fails to follow an unchanged approved design | Repair execution; do not reopen the design. |
| An ended commitment needs substantive reconsideration | Reopen only that commitment under the same ID, naming the concrete defect and affected scope; preserve the old confirmed version and unaffected conclusions. Ask and obtain ending confirmation again after the revision. |
| A new independent result is requested | Start its own ID; retain only relevant links to earlier grounds. |

## Keep effective meaning separate from history

Text is authority. `current.md` holds effective goals, constraints, necessary
reasons, and material open questions. `history.md` holds useful rejected or
superseded directions and key turns. Replace stale operative text when meaning
changes; appending a new rule while leaving its contradictory predecessor is
not a repair. Keep useful old reasons in history, and repair affected sections
of the same native spec during its writing or review. Do not write exploratory
drafts as approved decisions or accumulate reply transcripts, implementation
steps, or evidence logs. Ordinary execution state belongs to native task state
unless it changes agreed intent or an identified consumer needs it here.

Before authoring ordinary record drafts, use the
[fixed Markdown contract](references/record-format.md#fixed-markdown-contract)
and relevant [CLI/JSON contract](references/record-format.md#cli-and-json).
Retrieve the bodies of those sections, locating their heading boundaries as
needed; a section link does not request the whole reference file.
Read advanced sections only for the operation at hand, following the
[reference guide](references/record-format.md#read-for-the-current-operation);
reuse applicable content already in context. Mermaid projects useful current
relations or key turns; it is not authority and does not gain a node for each
revision. Do not remove effective text merely to shorten a diagram.

Apply these placement rules literally:

- `current.md` states operative rules and their still-relevant reasons. Earlier,
  proposed, rejected, or superseded directions and their reasons belong in
  `history.md`, not under current edge cases.
- For a separate future intent that has not started and has no qualifying
  event, retain only a generic boundary such as `A separate future intent is
  out of scope.` Keep that future intent's internal goals and constraints out
  of both files until it starts its own round.

Ordinary records remain two files; do not precreate empty archives, topic
indexes, or per-revision copies. For an unusually long unfinished round,
separate storage growth from meaning and round status:

- Archive complete older history events through the writer, using the
  record-format budget and stable event references. Keep useful turning-point,
  scope, condition, and exact-location entries in active history. Size alone
  never ends a round or changes its ID.
- Deduplicate effective content first. If distinct effective requirements still
  exceed the active reading budget, group them into real current topics.
  `current.md` retains global constraints and navigation covering every
  effective topic, its scope, conditions, and exact body location. Topic bodies
  remain current requirements, not optional history or substitute summaries.
- Locate history for a concrete question about rationale, old grounds,
  conditions, or conflict. If the entry does not establish relevance, expand to
  the related topic or round history as needed. A failed search does not prove
  an issue was never discussed.
- Preserve archived event text. Distinguish a later supersession from an error
  in the original record; an error is not a user changing their mind. Register
  corrections against the exact affected event and keep their entry visible
  from active history, archives, and saved versions. Read returned corrections
  with an old event; old text is not current authority. An offline old file
  cannot establish that no later correction exists.

For grouping or correcting material, read
[parts, navigation, and corrections](references/record-format.md#parts-navigation-and-corrections).
The root supplies semantic grouping and corrections. The mechanical writer
manages paths, dependencies, and reference consistency; do not hand-build
archive or saved-version paths.

## Use project-local deterministic mechanics

Every generated draft, temporary file, record, saved version, archive, topic,
and session binding belongs inside the project using BIC. Declare the output
location before generating files; use that project's `.tmp/` for temporary
work and pass the same boundary to any authorized delegate. Direct tool
temporary output there without global configuration changes. Resolved paths
must remain inside the project; aliases do not permit outside writes.

For a visual companion the user accepted, pass the consuming project root
as `--project-dir`. Before a cleanup that could remove a worktree used by
BIC, account for unique records, saved inputs, bindings and still-needed
drafts even when Git ignores them. If their disposition is unresolved,
keep the worktree. Cleanup alone grants no permission to move, commit or
delete them. Keep private paths, records and session IDs out of public
reports, including deferred items copied into pull requests.

Resolve the runtime-supplied path to this `SKILL.md` once before calling the
writer; never assume the target project contains companion source:

```bash
BIC_SKILL_MD="/absolute/path/supplied-by-the-runtime/SKILL.md"
BIC_SKILL_DIR="$(cd "$(dirname "$BIC_SKILL_MD")" && pwd -P)"
test -f "${BIC_SKILL_DIR}/SKILL.md"
```

Use `status --project PROJECT` for first record location, missing state, or a
concrete conflict. Reuse the exact project, ID, and revision established by a
recent successful operation when that state remains valid; a new write does
not itself require another status call. The root authors current/history drafts
and any structured update draft inside the project, then calls `apply` with
the exact expected revision. Use
`--update-draft PROJECT/.tmp/update.json` for the structured update described in
record-format. For a new round omit `--record-id` and use expected revision 0;
for an update provide the stable ID and current revision. After apply, validate
its returned ID and revision with
`validate --project PROJECT --record-id ID --current-only --expected-revision N`.
This checks that exact current revision and its necessary dependencies; it does
not audit other records or unrelated saved versions. Use full `validate` when
that broader integrity claim is needed; complete snapshots retain full validation.
A revision mismatch fails closed: re-read the affected authority, never
last-write-wins or invent a replacement. A failed broader audit does not by itself
invalidate an independently verified current revision; report the affected scope
and keep any work depending on the failed material unresolved.

All commands below use `python3 "${BIC_SKILL_DIR}/scripts/bic.py"`:

```text
validate --project PROJECT --record-id ID --current-only --expected-revision N
read --project PROJECT --record-id BIC-xxxx --current
read --project PROJECT --record-id BIC-xxxx --revision N
read --project PROJECT --record-id BIC-xxxx --revision N --event EVENT
save-version --project PROJECT --record-id BIC-xxxx --revision N
bind --project PROJECT --session-id SESSION --record-id BIC-xxxx --expected-revision N
bind --project PROJECT --session-id SESSION --lookup
migrate --project PROJECT --expected-schema 1
```

Use `COMMAND --help` for flags; record-format owns the complete contract.
`read --current` returns the actual effective revision. `read --revision N`
prefers that saved version, or returns the exact current revision if it equals
N and is not saved. Its source kind distinguishes these cases; an unsaved
current path is not a durable reference. It never substitutes a newer revision
for an unavailable old one. `--event` locates a specific event and relevant
corrections in either read mode.

After a successful apply and validation, use this compact receipt in the
user's language:

```text
BIC updated — BIC-0007 rev 3 | Delta: <only the semantic change> | validation: current revision + dependencies | state: commit_pending
```

On creation, add the returned current/history paths once. Later, repeat paths
only on request or for handoff. Binding saves the expected current revision
and records its exact project, session, ID, revision, and saved paths inside the
project's registry; consult
[binding and snapshots](references/record-format.md#project-local-binding-and-full-registry-snapshots)
when performing either operation. Setting a binding after current advances returns
`revision_conflict`; an existing binding or `read --revision N` can still resolve
the old saved version. Lookup is read-only, is not arming, and grants no write
ownership. A missing binding can be replaced by a complete explicit pointer,
never by guessing another record. Old `--plugin-data` calls return
`binding_migration_required` and leave the old external file unchanged.

Unsupported schema or unverified compatibility is read-only
`compatibility_hold`, not silent migration. For migration, read the schema
contract in [project layout](references/record-format.md#project-layout-and-publication)
and use project-scoped `migrate` only within actual migration authority.
Preserve legacy meaning and unknown ending status; never infer an ending
confirmation from an old spec, final, commit, or
release. Do not renumber old records, invent unsaved revisions, traverse other
projects, or modify old external binding state.

Use `commit-snapshot` only with explicit authority for a complete registered
BIC snapshot, including registered versions, archives, topics, and correction
dependencies. It is never record-scoped. Otherwise `commit_pending` is the
complete result. On write or commit failure preserve valid content and report
BIC-owned pending state, never whole-worktree cleanliness. Incomplete updates
are not effective revisions; recover only the affected unfinished operation.

## Save original versions when needed

An `end` update automatically saves the confirmed revision. Otherwise save a
version when a specific revision is used as a durable spec or handoff input.
Reuse an already saved identical version. Ordinary revisions and continued
reading in the same context do not trigger copies. A pre-ending saved version
remains explicitly unfinished; the later `end` update records and saves a new
revision containing the user's ending confirmation.

If this revision adds only the ending fact, it does not invalidate a spec whose
substantive input is unchanged. Revise affected design and evidence when
requirements change, not merely because the BIC revision number advances.

Use `save-version` to preserve the original current/history bodies, identity,
and their necessary topic/archive dependencies. Do not replace them with a new
handoff summary or a second design. Use returned paths rather than mutable
current paths for a durable version reference. A saved version records the
then-current grounds; it does not override newer user authority, and a BIC
revision does not update or reapprove an old spec automatically.

For dependent handoff, first complete apply successfully and capture the
returned project, ID, revision, and paths. Save that revision when the handoff
needs a durable reference, then pass its actual saved paths. A draft,
placeholder, or guessed version path is never a handoff pointer. State whether
the pointer requests current effective content or a particular saved version,
and what material the recipient needs to read. This applies when an independent
discussion ends before a later native spec is written.

## Use agreed input before the first dependent action

The root considers the associated current/history or exact saved input and
applicable corrections **before** the first judgment, question, proposed edit
or action that depends on it. This includes ended inputs and direct work
without a design document. Reuse exact content already in context. Otherwise
read the ordinary pair or use the long-record navigation above. Do not skip
agreed input just because chat seems sufficient. Without an association,
do not search for a plausible record. Arming starts no second exploration.

Follow the active native path under user, project and runtime authority.
Reuse only approvals already established for this scope. BIC adds no stages,
documents or approvals and waives no prerequisites. Keep existing briefs
and protocols authoritative. Tasks without BIC continue normally.

- A user who explicitly asked to brainstorm gets to answer consequential
  open choices. Selecting an approach does not approve an unseen design.
- Clear tasks and standalone one-file tools with obvious defaults can
  proceed where the native path allows. File count alone decides nothing.
  For a whole edit shown for approval, wait for the user's yes, then apply
  only that edit without adding a spec or plan. Reassess any expansion.
- Where the native first reply presented the complete short design and
  the user approved it, write it as approved and proceed to planning.
  Otherwise obtain the required design approval. Short designs skip the
  builder check. Preserve native plan review and execution-method choice.
- Permission for a throwaway spike covers only the experiment. Keeping its
  output is a new request. Skipping questions grants no additional authority.

## Match review input to the reader's job

**Author.** Combine actual BIC input with the conversation, project facts,
requirements and design analysis. Put the agreed scope, conditions, reasons,
evidence standard, approximations, limits and observable outcomes directly
in the same native design. Links alone cannot convey a requirement. Keep
withdrawn directions historical. A stronger guarantee or possible concern
alone does not reopen an accepted decision or add a completion condition.

**Project builder check.** Test whether the design stands alone. Give a
fresh reader only the design and native check instructions. No BIC pointer,
answers or prior conversation in the dispatch. Ask them to judge the text
without following source links. If a fresh reader is unavailable, follow
native self-check instructions and disclose that limitation.

**Root after the check.** Use the conversation, project and agreed BIC input
to fill answered gaps in that design. Mark minor calls as yours. Bring only
unresolved choices that affect the result to the user in the native question
round, then present the updated design for approval. Repairing an omission
alone does not change intent. No parallel BIC spec, review or approval.

**Other handoffs.** For authorized readers who actually need original
grounds, pass the exact pointer, reading scope and corrections in the
existing handoff. Respect restricted task review and re-review inputs.
Do not require full rereads or exhaustive mappings. Leave native Skills
unchanged.

When planning, put shared obligations in the plan header's `Global Constraints`
and specific values, exceptions and assertions in the owning task. Phase
introductions, Review Focus and closing notes alone may never reach that
worker as requirements. The controller runs closing checks before final
review. A cached brief, ledger or different worktree cannot establish a BIC
project, revision or writer. Fix actual gaps where they occur. Upgrading
alone does not invalidate approved plans.

When authorized intent changes, update the record before dependent work.
Implementation choices remain controller calls. In an applicable fidelity
review compare approved conditions, forbidden regressions and observable
proof against implementation evidence. Task names and test counts alone
cannot establish fidelity. BIC initiates no review or successor work.

## Recover the exact input or resolve this incident

Recover only from a valid explicit pointer or exact binding. Report the exact
project, record, revision, or file that failed. Check its explicitly associated
original location or known exact recoverable copies; this is recovery of the
same input, not a new approval step. Do not scan unrelated intent lines or
repeat exhausted searches without a new lead. Complete content of the exact
version already available in context satisfies the input despite a path failure.

Another revision, a summary, or memory reconstruction is not an exact copy.
Do not silently substitute it. Carry any registered correction with recovered
old content. Missing or stale association that leaves the intended record
unknown requires clarification, not selection of a plausible record.

If the exact input is unrecoverable and no decision covers this particular
missing input, state what is missing and that its impact cannot be fully known;
ask whether the user accepts proceeding without that input for this incident
when questions are allowed. If questions are forbidden, report the affected
work as unresolved and do not assume permission to omit the input.
The user may wait for recovery or explicitly change this incident's input
agreement. Do not ask again for an already approved incident decision or turn
it into permission to skip future inputs.

Continue discussion and preparation independent of the missing input while
awaiting the answer or material. Keep the dependent input obligation and
completion judgment open; do not claim the agreed BIC supplement was used.
If the user accepts omission, proceed within that decision and report the
limited input basis. Do not introduce a separate “native context is sufficient”
test: unread material cannot be established as dispensable by inspection of
other context.
