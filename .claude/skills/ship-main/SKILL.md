---
name: ship-main
author: human
description: "Sync docs, clean the tree, and push to main on GitHub. TRIGGER on /ship-main, \"ship it\", \"push this\", \"commit and push\". Content and work changes; for a rule, skill, or agent change run /os-maintain first. Not the built-in /ship, which works through a branch and a pull request."
scope: portable
user_invocable: true
agent: true
model: sonnet
depends_on:
  - .claude/agents/docs-sync.md
  - .claude/agents/git-sync.md
  - .claude/skills/ship-main/clean-cc-writes.py
depended_by:
  - CLAUDE.md
  - AGENTS.md
  - .claude/README.md
  - .claude/skills/checkin-notes/SKILL.md
  - .claude/skills/ingest-workflows/SKILL.md
---

# /ship-main - sync docs + push to GitHub

Renamed from `/ship`. Claude Code's built-in `/ship` uses that name, and it works through a branch and a pull request, while this repository commits straight to `main`.

Run these stages in sequence:

## Step 1: pull first

Sync with the remote before any later stage reads or edits a file. A ship that starts on a stale `main` fails two ways: docs-sync writes index entries against content that is about to change underneath it, and the push in the last stage is rejected for being behind.

```bash
git fetch origin                                                   # sandboxed; this is the only step that needs the network
git diff --name-only HEAD origin/main | grep -E '^\.(claude|agents)/'   # any output means protected paths are incoming
git merge --ff-only origin/main                                    # sandbox off only when the grep printed paths
git rev-parse HEAD origin/main
```

The pull is split in two because a sandboxed `git pull` that reaches a `.claude/` or `.agents/` path aborts halfway and leaves a half-applied tree. A fetch first, then a check of the incoming paths, decides the sandbox question before any file is touched, and the merge needs no network, so a sandbox-off merge cannot fail on connectivity. See the git pull worked example in `.claude/rules/sandbox-diagnosis.md`.

`--ff-only` is the point of the flag. A fast-forward is safe and silent. Anything else means local and remote have diverged, and that is a stop rather than something to merge past on the way to a push.

Three outcomes, handled differently:

- `Already up to date`: continue to Step 2.
- Fast-forwarded: name each commit that arrived, one line apiece, before continuing. A pulled commit can make a Step 2 doc edit unnecessary or wrong, so the later stages need to know what landed.
- Refused, whether for divergence, a dirty tree blocking the merge, or no upstream: stop the ship here and report it. Never fall back to `--rebase`, `--no-ff`, or a force of any kind to get past it. The owner decides how a divergence is resolved.

Record the pre-pull hash in the final report, per "snapshot before mutate" in `.claude/rules/system-design-patterns.md`, so the run has a known revert point.

## Step 2: docs sync

Use the `docs-sync` sub-agent to synchronize all documentation files.

Read `.claude/agents/docs-sync.md` for the full agent instructions. Key points:
1. Run `git diff --name-only HEAD~1` (or `git status --short` if uncommitted changes exist)
2. Use the routing table to identify affected docs
3. Read only affected docs
4. Make surgical edits  -  never rewrite files
5. Report what changed

## Step 3: clean the working tree

After docs-sync, remove three kinds of litter so they do not pile up in the working tree: Claude Code's empty `.cc-writes` staging folders, macOS `.DS_Store` files, and agent scratch files written inside the repository instead of the session scratchpad. Standing owner permission was granted for all three, so run this without asking.

Run the cleanup script with the sandbox disabled (the `.cc-writes` paths sit on the sandbox protected list, so deletion is denied under the sandbox):

```bash
python3 .claude/skills/ship-main/clean-cc-writes.py
```

Add `--dry-run` to list what would go, with the reason each target qualifies, without deleting anything. Use it when the scratch pass reports something you did not expect. Add `--include-ignored` only when the owner wants scratch folders inside gitignored folders removed too. `--help` prints usage and exits 0. Any other argument is an error, exits 2, and touches nothing, because the script parses its arguments before it reads the filesystem.

Targets the script leaves alone are listed under `SKIPPED, NOT DELETED`, each with a reason: `nested repository`, `ignored, pass --include-ignored`, `holds ignored files, pass --include-ignored`, or `symlink`. Read that list too.

How each pass stays safe:

- `.cc-writes` folders: the script uses `os.rmdir`, which removes empty directories only, so it can never delete a folder that holds a real file, and the main `.claude/` is never empty so it stays protected. It also removes any spurious `.claude` parent left empty.
- `.DS_Store` files: `os.remove` is a real unlink, so the guard is the match instead. The basename must be exactly `.DS_Store`, and the path must be a regular file, never a directory and never a symlink. macOS regenerates these on folder access, so removing them loses nothing.
- Scratch files and folders: six guards, because this pass has neither of the protections above. The match is anchored, git decides what is real, vendored trees are pruned, resolved targets must stay inside the repository, nested repositories are never entered, and ignored folders are skipped. Each one is spelled out below.

What the scratch pass matches, always as a whole name and never as a substring:

- Folders named exactly `scratch`, `scratchpad`, `_scratch`, `tmp`, `temp`, `_tmp`, or `_temp`
- Files whose stem (the name minus its one final extension) is exactly `scratch`, `scratchpad`, `temp`, or `tmp`, so `tmp.json` matches while `templates.py` and `temp.sensor.readings.md` do not
- Files whose stem is `untitled` alone or `untitled` plus a number, which covers the `Untitled 2.md` shape editors produce, while `Untitled_grant_draft.md` stays
- Files ending in `.tmp`, `.temp`, `.bak`, `.orig`, `.swp`, `.swo`, or `~`

The anchored match is the load-bearing guard, not a refinement. A substring match on `temp` or `scratch` hits real work in almost any repository: a `_templates/` folder, a document about temporal data, and every `tmpdir.py` inside a virtualenv.

Git decides what is real, and the comparison ignores case and Unicode form, so a case-insensitive file system cannot hide a tracked folder. A scratch-named path that git tracks is printed under `REPORTED, NOT DELETED` and left alone, because a file committed on purpose may hold real work whatever it is named. Read that list and decide each one yourself; the script never makes that call. If the git index cannot be read, the whole scratch pass is skipped and the script exits 1, since without the tracked set every match would look deletable.

Vendored dependency trees and transient working copies are pruned from the walk entirely: any `.git`, `node_modules`, `venv`, `.venv`, `env`, `site-packages`, `__pycache__`, or `worktrees` folder.

Nested repositories are never entered, in any pass. A directory below the repository root that holds a `.git` entry (a directory, a worktree file, or a symlink) is another repository, so the walk does not descend into it or target anything inside it. A final check before each removal tests every ancestor of the target up to the repository root for the same entry, and a scratch folder is also walked top to bottom, so one that holds a nested checkout anywhere below is skipped.

Ignored folders are skipped in the scratch pass only. The tracked-file guard cannot see inside a gitignored folder, so a `tmp` folder there can hold untracked work that exists nowhere else. The script asks `git check-ignore -q` about each scratch target and skips an ignored one unless `--include-ignored` is passed. It also skips a folder that holds ignored files, such as a `data.csv` under a `*.csv` pattern. If git cannot answer, the target counts as ignored. The `.cc-writes` and `.DS_Store` passes skip this check, because their targets are gitignored by design.

All three passes skip symlinked directories, which keeps the walk out of any external repositories linked into this one. Everything the script deletes is gitignored or untracked, so this step changes nothing in the commit; it only keeps the tree clean.

Before scratch removal, the script resolves each target and rejects the repository root, paths outside it, and directory junctions. Git comparisons use forward slashes on every platform so tracked paths remain protected on Windows.

## Step 4: git sync

After the cleanup, use the `git-sync` sub-agent to commit and push.

Read `.claude/agents/git-sync.md` for the full agent instructions. Key points:
1. `git add` each concern's files by path, one commit per concern
2. Show the user what's being committed
3. Commit with a clear, descriptive message
4. **NEVER add Co-Authored-By lines**
5. `git push` to origin
6. Report commit hash and sync status

## Exit checklist

Do not report the ship as done until every line is checked. A step that could not run is unrun, not passed, and is reported as such per `.claude/rules/goal-contracts.md`.

- [ ] The fetch, protected-path check, and `git merge --ff-only origin/main` ran before every other stage, and it either reported up to date or fast-forwarded cleanly with each arriving commit named. A refused pull is a stopped ship, not a ship that continues
- [ ] docs-sync ran, and every doc the routing table flagged was either edited or explicitly ruled out
- [ ] Any verification script this repo runs exited 0, and the exit code checked is the script's own. Piping a script through `tail` or `head` and reading `$?` returns the pipe's status, not the script's, which is how a red gate reads as green
- [ ] `clean-cc-writes.py` ran and exited 0, its output carried no `WARNING:` line, and the working tree holds no stray `.cc-writes` folders, `.DS_Store` files, or scratch files and folders. A `WARNING:` means a pass found targets and removed none, which is unrun rather than clean; the usual cause is the sandbox blocking `.cc-writes`, so re-run with it disabled
- [ ] Every path under `REPORTED, NOT DELETED` was read and ruled on, not scrolled past. A tracked scratch file is either real work that needs a better name or litter you delete by hand; leaving it unexamined is neither
- [ ] `git status --short` is clean, or every remaining entry is deliberate and named to the user
- [ ] Unrelated concerns went into separate commits, per `.claude/rules/git-workflow.md`
- [ ] No commit message carries a `Co-Authored-By` line
- [ ] Nothing being reported as shipped lives on a gitignored path
- [ ] `git rev-parse HEAD origin/main` returns identical hashes, which is the evidence the push actually reached the remote

## Important

- Pull before anything else. Every later stage assumes the working tree already matches the remote, and the push at the end assumes it too
- Always run docs-sync BEFORE git-sync (docs may create additional changes to commit)
- Run the working-tree cleanup (.cc-writes folders, .DS_Store files, and scratch files and folders) after docs-sync and before git-sync so the tree is clean before the commit
- Never widen the scratch patterns to a substring match to catch one more file. The anchored match is what keeps a `_templates/` folder and every virtualenv `tmpdir.py` alive, and widening it to reach a stubborn file is the verify-surface change `goal-contracts` forbids. Add a new whole-name pattern instead
- If docs-sync reports "no changes needed", still run the cleanup and git-sync if there are uncommitted changes
- If nothing to commit at all, report that and stop
