---
name: jira-sprint-tickets
author: human
description: "Learn a Jira project's live conventions, then review, draft, or create ticket batches with subtasks, approval-gated. TRIGGER on /jira-sprint-tickets, \"create sprint tickets\", \"review this Jira ticket\". Domain context comes from project-context skills."
scope: portable
user_invocable: true
argument-hint: "[review <issue-or-board> | draft <goal> | create]"
depends_on:
  - .claude/rules/writing-style.md
  - .claude/rules/parallel-first.md
depended_by:
  - CLAUDE.md
  - AGENTS.md
  - .claude/README.md
  - DEPENDENCIES.md
  - SYSTEM_OVERVIEW.md
---

# Jira sprint tickets

Learn the target Jira project's actual conventions from live evidence, then produce self-contained tickets and useful subtasks without copying stale metadata from an unrelated issue. Use this skill for any Jira project. Load a project-context skill as an evidence source when one exists, and resolve project keys, fields and workflow states from the target project.

## Modes

| Invocation | Result |
|---|---|
| `/jira-sprint-tickets review <issue-or-board>` | Read-only review of structure, metadata, hierarchy, and reusable conventions |
| `/jira-sprint-tickets draft <goal>` | Parent-ticket and optional subtask preview with unresolved metadata shown explicitly |
| `/jira-sprint-tickets create` | Create only the previously approved preview, parallelize independent writes, then verify every mutation with a second authenticated read |

## Confirm creation metadata

For `draft` or `create`, check the session for these explicit user choices. Ask for each missing choice, one question at a time:

- Epic or parent: The exact existing issue key, a named parent to be created in the approved batch, or an explicit decision to use no Epic when the project permits it. Every subtask still requires its direct parent.
- Estimate: The story-point value and where it applies, or an explicit decision to leave the ticket unestimated.
- Tags: The exact Jira labels, including the applicable project tags. Ask which target-project tags apply; do not carry labels over from another project. An empty label set needs explicit confirmation that no tags apply.

Reuse choices already supplied for this work; do not ask again. For batches, confirm which tickets share a choice and which need separate values. Live conventions, exemplar metadata and Jira defaults are evidence, not user confirmation.

A draft may show unresolved choices. Creation must wait until all three are confirmed for every ticket, even if the user approves a preview that still contains unknowns.

## Establish the project profile

Before drafting, inspect the named board and at least one user-approved exemplar from the same project. Record:

- Project key, board ID and board type.
- Issue type, description structure and workflow state.
- Parent or Epic relationship and the field that stores it.
- Sprint field and verified sprint ID.
- Labels, including exact stored spelling and the board filters that consume them.
- Story-point field and whether estimates live on the parent, subtasks or both.
- Assignee, priority, component, fix version and due-date conventions.
- Subtask structure, ownership, estimates and sequencing.
- Source links, issue links, remote links and closure evidence.
- Create and edit metadata, including required fields, defaults, and fields unavailable through standard screens.
- The board rule for backlog placement and how a newly created issue is proven visible there.

Do not assume that a field ID, label, workflow, screen or hierarchy from one Jira project applies to another. Re-resolve field IDs and editable metadata for the target project.

## Review the exemplar

Separate the result into three categories:

- Reuse: Description structure, evidence discipline, acceptance-criteria style and verified project conventions.
- Ask: Sprint, parent, assignee, estimate, labels, component, priority, versions, due date and any judgment-dependent subtasks.
- Do not copy: Status, resolution, dates, links, ownership, estimates or labels that describe the exemplar's old state rather than the new work.

Check whether the parent remains understandable without its subtasks. Subtasks are justified only when they represent separately trackable outcomes, handoffs or ordered checkpoints. Do not convert a small checklist into empty subtasks.

Rewrite credential-oriented work as an access outcome. Use language such as `obtain and validate approved access`, not `get login credentials`. A ticket may record the request path, owner, access scope, smoke-test result, and blocker. It must not contain passwords, tokens, certificates, private keys, full connection strings, or other secret values.

## Draft the parent ticket

Write the summary in Jira's Summary field. By default, the description has only these three sections:

```text
Background
Why the work exists, what is already known and what remains unresolved.

Expected result
The observable deliverable or changed state.

Acceptance criteria
- Testable completion condition
- Required content or important boundary
- Evidence, review or verification condition
```

Do not add References, Notes and references, Current state, or other sections unless the user explicitly requests them. Do not insert reference lists into the three permitted sections as a workaround. Keep source evidence in the local working record; add Jira links or attachments only when separately authorized. Put necessary constraints and unknowns in Background or Expected result, and keep Epic and sprint placement in Jira's fields.

Default to the shortest description that makes the work understandable and verifiable:

- Parent ticket: Aim for 100 to 200 words. Use one short Background paragraph, one short Expected result paragraph, and at most three acceptance criteria.
- Acceptance criteria: Use one to three short sentences in plain language, one observable outcome per bullet. Apply this limit to new tickets and revisions of existing tickets. Do not hide a long checklist inside three bullets, nested lists, or compound paragraphs. Put procedures, field lists, test cases, and detailed evidence requirements in the linked plan or supporting document.
- Subtask: Default to an action-oriented title with no description. Add a description only when the user explicitly requests one or a verified project requirement makes it necessary.
- Keep shared context, scope, and completion boundaries in the parent. Put detailed implementation notes, research history, and test evidence in linked artifacts instead of repeating them across subtasks.
- When a subtask description is approved as an exception, use only the minimum detail needed for the handoff. Do not repeat the parent description.
- Do not repeat the same boundary in every section. State it once where it most affects interpretation.
- The word-count ranges are defaults. The three-criterion limit is a hard maximum unless the user explicitly requests otherwise; complexity alone is not an exception. Keep necessary technical detail in the linked plan or supporting document.

For research or discovery work, also name the decision question, audience, source boundary, required contents, unknowns and exclusions. For bugs, include environment, reproduction steps, actual result and expected result.

## Link only shared sources

- This is an access check for links the user has authorized, not a requirement to add references to a ticket. Keep the three-section description format above unless the user requests an exception.
- Link documents and pages only when they are shared with the ticket's intended audience. Apply this to descriptions, comments, attachments, remote links, and shared planning pages.
- Do not link personal-only repositories, private notes, local files, or workstation paths. A document can inform drafting without becoming a ticket reference.
- Use an established team-shared source or obtain the user's confirmation that the specific document is shared with the intended readers. The agent's ability to open a URL, or its presence on GitHub or Confluence, does not establish audience access.
- If sharing is unknown or the only copy is personal, omit the link and keep the ticket understandable on its own. Record the reference gap locally rather than linking an inaccessible plan. Detailed checklists still belong outside the ticket; this does not relax the three-criterion limit.
- Do not publish, upload, copy, or change sharing permissions merely to make a personal document linkable. Those actions require their own authorization. Never restore a personal-only link the user removed.

## Draft subtasks

Each subtask needs:

- An action-oriented summary that is understandable without opening a description.
- A direct parent link.

Leave the description absent by default. Add one only when the user explicitly requests it or the target project's verified create metadata requires it. When a description is needed, keep it concise and include only child-specific context or verification that the parent does not already provide.

Order subtasks by dependency when sequence matters. Keep shared scope, expected result, acceptance criteria, and exclusions in the parent instead of duplicating them in every child.

When test execution depends on data or configuration, make the test contract observable. Name the approved fixture, fields or schema, index or query configuration, representative cases, expected results, pass conditions, and known limits. A demo script is useful only when it reproduces the agreed checks without embedded credentials.

## Summarize tickets in a shared planning page

A shared planning row is a summary, not another ticket description. Follow the user's corrected example and the project-context skill's format for that destination. Do not export the full ticket template, subtask lists, estimates, labels or meeting details into a compact row merely because those details are available.

When the project format calls for one outcome sentence and parent issue references, keep that exact level of detail and preserve the destination's native issue-link or macro style. Leave optional cells blank unless the user supplies content specifically for those cells; do not invent filler such as "to be confirmed." Keep the complete descriptions, acceptance criteria and scheduling details in Jira.

This applies to shared-page summaries. It does not shorten required Jira descriptions or authorize a page write.

## Plan the mutation graph

Before previewing creation, classify every proposed write:

- Independent: Tickets with no parent-key, returned-ID, or shared-state dependency. Create these concurrently after approval.
- Barrier: A child needs its returned parent key, or a field update needs the created issue key. Complete and verify the prerequisite first.
- Independent after barrier: Once the parent exists, create its mutually independent children concurrently.
- Shared configuration: Board, sprint, rank, workflow, or project-setting changes. Keep these sequential and separately approval-gated.

Give parallel workers disjoint issue ownership. Never let two workers search and create the same summary. Parallelism changes scheduling, not the approval boundary or verification standard.

## Preview and approval

Before any Jira write, show:

1. Parent summary and complete description.
2. Metadata table with confirmed values, proposed values and unresolved fields. Always show Epic or parent, estimate (including `unestimated`), and exact labels for each ticket or explicitly shared batch.
3. Subtask summaries and description state. Mark each description `absent` by default, and show complete text only for an approved exception.
4. Creation order and every planned Jira mutation.

Include project-specific or internal update routes as distinct mutations in the preview. Ask for explicit approval of the complete preview. Approval to inspect or draft does not authorize creation, updates, transitions, comments, board changes or deletion.

Subtasks default to title-only. Mark that choice in the preview and verify after creation that the description is absent. A parent or standalone ticket may omit its description only when the user explicitly requests title-only creation. Do not silently drop a required description because the draft is incomplete.

## Prevent duplicate and ambiguous writes

Immediately before each create:

1. Search the target project for the exact summary and inspect close matches.
2. For a subtask, scope the search to the intended parent.
3. Reuse or report one unambiguous existing match instead of creating a duplicate.
4. Stop when multiple plausible matches make the target ambiguous.

A create error can have an unknown outcome. Never retry blindly. Search again for the exact issue, reconcile the returned key when one issue exists, and retry only when Jira proves that nothing was created. If the second create fails, stop and report the partial state.

## Create and verify

After approval and confirmation of the required creation metadata:

1. Run the last-moment duplicate checks.
2. Create independent parent or standalone tickets concurrently with only approved metadata.
3. Read every created or reconciled issue back and verify its summary, description state, type, hierarchy, labels, sprint, assignee, priority, and other approved fields.
4. After each parent-key barrier passes, create its independent approved subtasks concurrently.
5. Read every subtask back and verify its direct parent, summary, description, issue type, and approved metadata.
6. Apply separately approved sprint, estimate, rank, link, or transition changes only through a verified route. Read each issue again after the update.
7. Query the named board or backlog and prove that every intended parent appears in the requested location and workflow state.
8. Report every key and URL plus created, reused, reconciled, failed, and unrun states.

If a field cannot be set through the standard issue endpoint, do not silently substitute an internal endpoint. Explain the limitation and ask before using a project-specific alternative.

Do not delete or roll back successfully created issues when another item in the batch fails. Preserve the partial state, stop dependent writes, and report what exists. A corrective mutation needs a new preview and approval.

## Permissions

Allow:

- Read named Jira boards, issues, field metadata, filters and sprint metadata.
- Review live issues and draft previews without modifying Jira.
- Save a local source snapshot when the user explicitly requests a pull, synchronization or named-item import.

Ask:

- Before creating, updating, assigning, estimating, linking, transitioning or commenting on Jira issues.
- Before changing board configuration or using an internal project-specific write endpoint.
- Before retrying a failed write when the exact-state reconciliation is not conclusive.
- Before reusing metadata whose meaning is unclear or whose value is not supported by the new work.

Deny:

- Never print, copy or store Jira credentials in tracked files or chat.
- Never copy assignee, sprint, estimate, status, resolution, due date or labels from an exemplar without confirming they apply.
- Never claim creation or update success without a second authenticated read.
- Never blind-retry a create, parallelize dependent mutations, or let multiple workers own the same issue target.
- Never put credential values or private connection details in a ticket, comment, script, log, screenshot, or tracked file.
- Never add personal-only or unconfirmed-access document links to Jira or a shared planning page.
- Never delete Jira issues through this skill.

## Exit checklist

- The target board, project and exemplar were verified live or clearly labeled unavailable.
- Project-specific field IDs and label behavior were rechecked.
- The parent description contains only Background, Expected result and Acceptance criteria, with no reference section or reference list, unless the user explicitly requested an exception. It is self-contained and has at most three short, plain-language acceptance criteria, each describing an observable outcome without a hidden checklist.
- Every subtask title is action-oriented, independently understandable, linked to the parent, and description-free unless an exception was explicitly approved.
- Unknown metadata remains unresolved rather than invented.
- Before creation, Epic or parent, estimate or intentional lack of estimate, and exact labels were explicitly confirmed for every ticket; labels include the explicitly confirmed target-project tags.
- The full batch was previewed before any write.
- Independent writes ran concurrently while parent-key and returned-ID dependencies remained explicit barriers.
- Exact-summary checks ran immediately before creation, and every ambiguous outcome was reconciled before any retry.
- Every approved mutation was verified with a second read.
- The named board or backlog confirms final placement.
- Partial failures distinguish created, reused, reconciled, failed, and unrun items without destructive rollback.
- Credentials and unnecessary personal information were not emitted.
- Every document/page reference is confirmed shared with the intended readers; personal-only and unconfirmed-access links are omitted.
- Any shared-page summary matches the user's destination format without copying ticket detail into it or filling unspecified optional cells.

The test: could a teammate understand the parent and each subtask title without private context, verify when the parent is done, and distinguish copied project convention from metadata chosen for this specific work?
