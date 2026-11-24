---
name: sandbox-diagnosis
description: Before disabling the sandbox for a failed command, classify the failure (filesystem deny, Layer-7 HTTPS block, Layer-4 SSH) and apply the durable fix that keeps the security boundary intact
scope: project
depends_on:
  - .claude/rules/goal-contracts.md
  - .claude/rules/self-eval-loop.md
depended_by:
  - CLAUDE.md
  - SYSTEM_OVERVIEW.md
  - .claude/README.md
  - DEPENDENCIES.md
  - .claude/agents/git-sync.md
---

## Diagnose before disabling the sandbox

The sandbox is a security boundary. `dangerouslyDisableSandbox: true` removes it for one command. Reaching for it on the first failure trades that boundary for convenience and hides a fixable root cause. Before you disable anything, classify the failure. Most sandbox failures have a durable fix that keeps the boundary intact.

### The four failure classes

| Symptom | Class | Durable fix | Override needed? |
|---------|-------|-------------|------------------|
| "Operation not permitted", "could not lock", write blocked to a path outside the allowlist | Filesystem deny | Write to an allowed path (scratchpad, repo dir). If a protected path legitimately must change (e.g. `.git/config`), that one write needs the override. A `git pull` whose incoming commits rewrite protected paths (e.g. `.claude/skills/`) is one named operation and takes the override for the fast-forward step only: fetch sandboxed, check the incoming paths, then run `git merge --ff-only origin/main` once with the override. | Only for the single protected-path write, or a named protected-path operation such as that fast-forward |
| Connection refused or blocked to an `https://` host | Network Layer-7 | The proxy allows HTTPS to allowlisted hosts. Add the host with `/sandbox`. | No |
| `OSStatus -26276`, `SSLCertVerificationError`, or `x509: failed to verify certificate` while the host is already allowed | macOS trust service blocked | The sandbox blocks the macOS certificate trust service, so allowlisting the host cannot help. Python tools: set `PIP_USE_DEPRECATED=legacy-certs` as an environment variable, or point the tool at certifi. Go binaries (`rclone`, `gh`) ignore `SSL_CERT_FILE` on macOS and have no in-sandbox fix: run that one read-only command with the sandbox off, with secrets in environment variables, never arguments | Python: no. Go binaries: yes, one read-only command at a time |
| Connection fails to a raw TCP or SSH endpoint (e.g. `git@github.com:22`) | Network Layer-4 | The HTTP proxy cannot tunnel raw SSH regardless of allowlist. Switch the tool to HTTPS (e.g. `git remote set-url` to `https://`). | Only as a last resort if no HTTPS path exists |

The load-bearing line: `/sandbox` tunes the HTTPS allowlist. It cannot make SSH work. If the failure is SSH, do not add hosts to the allowlist and do not disable the sandbox. Switch to HTTPS.

### Worked example: git push over SSH

`git push` failed under the sandbox because `origin` was an SSH remote (`git@github.com:...`). SSH is Layer-4; the sandbox proxy is Layer-7, so it could never tunnel the connection. The durable fix was one command:

```bash
git remote set-url origin https://github.com/<owner>/<repo>.git
```

After that, pushes ride the already-allowlisted HTTPS path with no override. `github.com` and `api.github.com` are allowlisted for HTTPS. The `.git/config` write itself was filesystem-denied and needed the override once, which is correct: `.git/config` is protected precisely because it controls the push destination.

### Worked example: git pull into protected paths

`git pull` failed under the sandbox because the incoming commits rewrote files under `.claude/skills/`, which sit on the sandbox write-protection list. The fetch itself succeeded, HTTPS reached GitHub fine; only the working-tree checkout was denied ("unable to unlink old '.claude/skills/.../SKILL.md': Operation not permitted"). This is a Layer-1 filesystem deny, not a network problem, so `/sandbox` does nothing for it. A pull is a legitimate, named write to protected paths, so the sandbox override is correct for the write. The durable fix is to never pull in one step:

```bash
git fetch origin                                                   # sandboxed; the only network step
git diff --name-only HEAD origin/main | grep -E '^\.(claude|agents)/'   # any output means protected paths are incoming
git merge --ff-only origin/main                                    # dangerouslyDisableSandbox: true only when the grep printed paths
```

The split matters twice. The protected-path check runs before any file is touched, so the half-applied tree below never forms. And the merge needs no network, so a sandbox-off retry cannot fail to reach the remote. `git-sync` and `/ship-main` Step 1 both use this form.

The trap: the first sandboxed attempt does not fail cleanly. Git begins the fast-forward checkout, mutates some files, then aborts when it hits the first protected path, leaving a half-applied working tree (files deleted or modified toward the target while HEAD still points at the old commit). Do not retry the pull on top of that mess. Git refuses with "local changes would be overwritten" and "untracked files would be overwritten," because the half-applied changes now look like local edits.

Recover to the last good commit first, then pull clean:

```bash
git reset --hard HEAD          # revert the half-applied tracked changes (sandbox off for protected paths)
git clean -fd <scoped path>    # remove untracked files the abort scattered, scope to the touched dir
git merge --ff-only origin/main   # clean fast-forward (sandbox off; the fetch already ran, so no network)
```

This recovery is safe only when the tree was clean before the pull, so confirm that first (`git status --short` empty at the start). `reset --hard` and `clean` discard uncommitted work, so if the pre-pull tree held real local edits, stash them instead. Before assuming the incoming "deletions" are real, read what the commits actually do (`git diff --stat <old> origin/main`): a folder reorganization shows as `rename ... (100%)`, not a delete, so nothing is lost. Prove the result the same way as a push: `git rev-parse HEAD origin/main` must match and `git status --short` must be empty.

### The untrack trap

A pull of a commit that stops tracking files (for example a "keep local only" change that adds a folder to `.gitignore` and runs `git rm --cached`) deletes this machine's copies of those files, because git removes what the incoming commit no longer tracks. Check first with `git diff --name-status HEAD origin/main` and look for `D` lines whose paths the incoming `.gitignore` now ignores. Before pulling, back them up with `git archive <old HEAD> <paths> | tar -x -C <backup dir>`, pull, then copy them back. They stay local and untracked, which is what the commit intended.

### Prove the fix, do not assert it

After a durable fix, verify with evidence from the actual command path, not a claim that it works. For a push over HTTPS, the proof is that the remote actually advanced: push, then compare the local and remote commit hashes.

```bash
git push origin HEAD
git rev-parse HEAD origin/main   # both hashes must be identical
```

Identical hashes prove the push authenticated (a rejected or read-only credential leaves `origin/main` behind) and reached the remote through the sandbox proxy. To check auth before pushing without touching the remote, `git ls-remote origin >/dev/null && echo reachable` returns exit 0 only when the credential works. This is the same discipline as `goal-contracts` (stop on verified evidence) and `self-eval-loop` (the check comes from outside the maker).

Do not capture a verbose HTTPS auth trace to prove a push. `GIT_CURL_VERBOSE=1` and `GIT_TRACE_CURL=1` print the request headers, and `GIT_TRACE_REDACT` masks only the older HTTP/1.1 log format, not the HTTP/2 frame trace curl emits when the server negotiates `h2` (the default for GitHub). In one run, a verbose push captured for handshake evidence printed the `Authorization: Basic <token>` header in cleartext into the session transcript, forcing a credential rotation. The hash comparison above proves the same thing and leaks nothing.

### Three-state permissions

Allow:
- Classify a sandbox failure into one of the four classes before acting
- Add an HTTPS host to the allowlist via `/sandbox` for a Layer-7 block
- Apply a durable protocol switch (SSH to HTTPS) for a Layer-4 block
- Retry once with `dangerouslyDisableSandbox` for a single, named, protected-path write that legitimately must happen (e.g. `.git/config`), or a named protected-path operation such as a `git pull` whose incoming commits rewrite `.claude/` files
- Recover a half-applied pull with `git reset --hard HEAD` plus a scoped `git clean`, then fetch and fast-forward with `git merge --ff-only origin/main` rather than pulling again, but only when the tree was verified clean before the pull

Ask:
- Before disabling the sandbox for anything broader than a single named command

Deny:
- Never reach for `dangerouslyDisableSandbox` as the first move on a network failure
- Never add hosts to the allowlist to "fix" an SSH failure (the allowlist does not touch Layer-4)
- Never claim a fix worked without evidence from the actual command path
- Never capture a verbose HTTPS auth trace (`GIT_CURL_VERBOSE`, `GIT_TRACE_CURL`) to prove a push; `GIT_TRACE_REDACT` does not cover the HTTP/2 frame trace, so the token leaks in cleartext. Prove with the hash comparison instead.

The test: before disabling the sandbox, did I classify the failure (filesystem, Layer-7 HTTPS, Layer-4 SSH, or blocked macOS trust) and try the durable fix that keeps the boundary intact?
